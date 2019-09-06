See also the [frontend Getting Started page](https://github.com/wsi-cogs/frontend/wiki/Getting-Started).

## Libraries in use

Amongst others:

- [aiohttp] (NB: we use version 3.5.1, because later versions break the tests: [aio-libs/aiohttp#3968](https://github.com/aio-libs/aiohttp/issues/3968))
- [SQLAlchemy]
- [APScheduler]
- [Jinja2]

The tests use [unittest], with some [Hypothesis] thrown in for good measure.

[aiohttp]: https://aiohttp.readthedocs.io/en/stable/
[APScheduler]: https://apscheduler.readthedocs.io/en/latest/
[Hypothesis]: https://hypothesis.readthedocs.io/en/latest/
[Jinja2]: https://jinja.palletsprojects.com/en/2.10.x/
[SQLAlchemy]: https://www.sqlalchemy.org/
[unittest]: https://docs.python.org/3/library/unittest.html

## Where to start

The entrypoint for the application is [`cogs/main.py`].

## Conventions

- The application has a singleton `Database` God-object, which lives for the lifetime of the application; this provides convenience methods to interact with the database, such as finding projects with a particular ID.
- Various things (e.g. `Scheduler`, `Database`) inherit from a [custom logging mixin](https://github.com/wsi-cogs/backend/blob/2c0c500dcaf7ebbd4d70dc6fb27f0621cde4beb2/cogs/common/logging.py#L34), meaning that you can call `.log()` on them and it will go to the `"cogs"` logger – note that this mixin only accepts two arguments, so you have to format the log message with any variables yourself.

[`cogs/main.py`]: https://github.com/wsi-cogs/backend/blob/master/cogs/main.py