## Claude instructions for migrating from cherrypy/webpie to FastAPI

* migrate this project from webpie to FastAPI for URL routing, etc.
* make a PR for this on the github project
* write code for python 3.11
* Modify the code to use [FastAPI](https://fastapi.tiangolo.com/) rather than [cherrypy](https://docs.cherrypy.dev/en/latest/)
  or [webpie](https://pypi.org/project/webpie/)
* in CherryPy code read any `_cp_dispatch()` methods to deduce parameters to be parsed out of paths in FastAPI routing decorators.
* add exception_handler routines to give similar error responses as the original as described [here](https://fastapi.tiangolo.com/tutorial/handling-errors/)
* maintain the grouping into classes by using [Class Based Views](https://fastapi-utils.davidmontague.xyz/user-guide/class-based-views)
* convert the relative routing by CherryPy `tree.mount()` calls or webpie `WPHandler()` sub-classes to direct, full-path routing using `APIRouter()` based  `@router.post()`,  `@router.get()`, etc. decorators
* Use `fastapi.responses.PlainTextResponse` and similar class constructors to return the same types of response text as the original, where needed because FastAPI expects data to convert python values to JSON responses by default.
* use python logging() in place of cherrypy.log()
* use `request:fastapi.Request` parameters to methods in place of cherrypy.request references as described [here](https://fastapi.tiangolo.com/reference/parameters/?h=request%3ARequest)
* use `response:fastapi.Response` parameters to methods in place of cherrypy.response as described [here](https://fastapi.tiangolo.com/reference/response/?h=response%3AResponse)
* if the code has an application= endpoint for running it under UWSGI, use the `a2wsgi` package to generate the migrated one, as described [here](https://stackoverflow.com/questions/74887734/how-to-deploy-fastapi-app-on-shared-hosting-using-wsgi-server)
* Use full urls on the method routing decorators, rather than prefix-ed routers for each  class.

