What happens after submission?
==============================

Editing a story
---------------

A submission stays out of the public feed until approval. An editor can
return it with a note. If the journalist edits an approved article, it
also goes back to the queue. That stops unreviewed changes going live.

Checking delivery
-----------------

Approval saves the story first. Each subscriber gets a separate message
so their address stays private. The server then calls ``POST /api/approved/``
using the editor's token. A new log returns 201 and an updated log returns 200.

If logging fails, the story stays live. An editor can check
``GET /api/approved/`` and retry the log with the article ID, for example
``{"article": 12}``. This records the event without emailing readers again.

Reading the API
---------------

Create a local account, then send your username and password as JSON to
``POST /api/token/``. Keep the returned token private. Send it in the
``Authorization`` header as ``Token <token>`` for each request.

* Use ``GET /api/me/`` to check the account.
* Use ``GET /api/articles/subscribed/`` as a reader to check your feed.
* Use ``POST /api/newsletters/`` as a journalist or editor with a title,
  description and list of approved article IDs. A draft or missing ID
  returns 400 and the issue is not created.
