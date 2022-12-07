# Why?

Dependency injection is a powerful pattern that allows us to separate creating and resolving dependencies from performing logic on code. However it has a lot of drawbacks that prevent it from being adopted widely in Python. Pokey attempts to address these drawbacks with the following design goals:

- Benefits beyond testing
- Framework-agnostic
- Pythonic interfaces
- Immutability wherever possible
- Distinctly named injection sites
- Default implementations solve a huge majority of cases
- Obvious caching and scope behavior
- Meaningful introspectability
- Minimal performance impact

In most forms, it is primarily useful for testing, without many obvious runtime applications other than some minimal ones to delay configuring some things (such as a database).  And it enforces a pretty different code style for this one benefit. While I think ease of isolated testing is a _huge_ benefit, not all developers agree, and don't find the trade-off worth it. So this is one design goal: _Pokey will provide benefits beyond testing_.

Some of the well-known existing examples of dependency injection in Python are in dedicated frameworks. Pytest and FastAPI come to mind as the most prominent examples, with their fixtures and `Depends` parameters respectively. However useful these are, they are inherently tied to those frameworks and are basically useless in code that doesn't need those applications.  This informs another design goal: _Pokey will be framework-agnostic, and can be used in an a-la-cart fashion._ This means that even a library intended to be used by other applications could  use Pokey internally, and the application developer could choose to take advantage of this or not.  For applications that use Pokey, we will attempt to provide integration or at least smooth co-existence with other dependency injection frameworks.

The existing attempts to provide a-la-carte dependency injection in Python seem to borrow concepts from Java wholesale into the language, in a way that feels unnatural and un-_Pythonic_.   Seeing prominent references "Container" and "Provider" classes gives me a strong [kingdom of nouns](https://steve-yegge.blogspot.com/2006/03/execution-in-kingdom-of-nouns.html) vibe that doesn't seem to fit my mental model of the Python language.  And typically using these things means having control of application launch in order to initiate wiring, which isn't compatible with our goal of being framework-agnostic. So that's another goal: _Pokey will have a Pythonic interface_.

Pokey is written with the goal of supporting a coding style that favoring immutable objects and pure-ish functions. Although there's nothing really stopping you from using it on methods that mutate objects, or from mutating global state in a dependency provider, Pokey itself uses frozen objects and HAMT-based immutable dictionaries to define its bindings, caches, and overrides.  All state is either the append-only nature of the root bindings (which we attempt to enforce to be defined at or near import time), or is stack-based, using thread-local or context-local immutable storage for caches and override bindings.  Override bindings are handled with `with`-based stack-level constructs, and are intended mostly for use in testing or injecting config to deep call sites from the extern.  All of this is intended to limit bugs and confusion by sticking with _immutabitlity wherever possible_.

Injection sites in Pokey all have a name that is intended to correspond to a globally accessible function or binding.  These names are interned as fully-qualified "entry-point" style syntax: `package.module:object.property`.  This is to permit introspection and dynamic overrides.  This was a reaction to two alternate ways of doing this: 1) Pytest-style parameter-name injection sites, which can make it very hard to disambiguate where a particular fixture is defined because of their lack of namespacing and complex cascading rules; or 2) type-based providers that assume there is only one-provider per type and inject on that, since that would lead to a proliferation of classes or at least newtypes. So instead, we opt for a distinct fully-qualified name to each potential injection sites.  This also means that the code can be used with or without static typing.

In the pursuit of keeping config local and easy to reason about, and in recognition of the fact that most of the time we know what class/object we want, the dominant way of specifying a dependency, `pokey.wants`, accepts a default factory function that will be called to provide the desired feature at first call time. This allows for the dominant mode of "I know what I want to do in prod, but probably someone will want to override this in testing" to work easily and clearly.

```python
def get_requests_session():
    return requests.Session()

@pokey.injects
def fetch_status_page(status, session=pokey.wants(get_requests_session)):
    r = session.get(f"https://httpstat.us/{status}")
    r.raise_for_status()
    return r.text()
```

In this simple example, calling `fetch_status_page(200)` returns "200 OK" from calling httpstat.us as one might expect in prod, but allows us to isolate the logic in testing by injecting a fake session that will do what we want without making http calls.  Instead of requiring mocking/patching, we make the function's interface able to accept what it needs, but assume that for regular users there's an obvious default way we want to do it.  This makes it easy to run this function without even realizing we're using Pokey at all.

For caching, there are only two behaviors: cache inside the current cache scope, or do not cache and call it every time.  Caching is thread- or async-context-local, so anything cached in a specific thread or async context will not be shared with other threads or async contexts, unless those scopes are explicity copied over when those threads or contexts are created.  This behavior is to prevent data from different threads from every affecting one another. Uncacheable factories can be used when there is a need to create a mutable object.  It is recommended to return immutable objects from cacheable factories.

Injection sites can be bound to with "dynamic scope" using the `with pokey.bind_value(injection_site_name, value): ...` or `with pokey.bind_factory(injection_site_name, factory, cacheable=False): ...` constructs, which binds an injection site by name for the extent of the stack.  This is intended as an aid to testing, but can be used to inject to config to remote call sites without threading variables through a long call stack.  It can also be used by frameworks to set config options to be consumed by abritrary callees in the call graph.  When the `with` block exits, all bindings are reset to their original values, or unset if they were previously unset.  This feature is thread and context local.

Pokey aims to support introspectability, so that calling code or even analysis code can determine what the call graph of a particular function might look like: i.e. what dependency sites will need injection to call a particular function. It maintains an inspectable graph of dependencies. Functions that do not need `pokey.injects` can use `pokey.uses` to add metadata to declare their reliance on pokey features so that they are seen as part of the call graph, even if they don't need injection. This is intended to help support libraries building around Pokey to know what can be configured about a particular function call, and to be able to expose these configuration options in the manner of their chosing.  For, example, a CLI program could conceivably use this information to dynamically construct command line options that could be converted into pokey bindings.

Finally, Pokey aims to have minimal performance impact. Although calling injected functions requires overhead of an extra function call and resolution, decorated functions should be able to return an optimized `partial()` that can be used in a hot loop to avoid excessive delay due to the resolution overhead.  In addition, we'll measure performance and look to alternate implementation methods (e.g. C extensions if necessary) to speed resolution calls if necessary.