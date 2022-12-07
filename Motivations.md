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

In this simple example, calling `fetch_status_page(200)` returns "200 OK" as one might expect in prod, but allows us to isolate the logic in testing by injecting a fake session that will do what we want.  Instead of requiring mocking/patching, we make the function's interface able to accept what it needs, but assume that for regular users there's an obvious default way we want to do it.  This makes it easy to run this function without even realizing we're using Pokey at all.

