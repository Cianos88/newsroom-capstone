Red Devils Newsroom
===================

A United fan might follow a match reporter, a publication or both.
The byline on each story decides who gets the email when an editor approves it.

Try a story
-----------

Start with the setup instructions in the repository README. Use separate
browser profiles or sign out between roles. The sample accounts cannot log in.

#. **Journalist** — Join as a journalist. Open **My newsroom**, choose
   **Submit a story** and submit an independent piece.
#. **Reader** — Join as a reader. In **My sources**, follow the journalist.
#. **Editor** — Join as an editor in the local demo. Open **Review queue**
   and approve the piece. Look for its title on **Latest** and in the
   terminal running Django. In Docker, use ``docker logs newsroom``.

To try the same workflow with a publication, create one under **Publications**
as an editor and add the journalist. Submit the next piece under that name.
This time the reader needs to follow the publication to get the email.

.. toctree::
   :maxdepth: 2

   workflow
   reference
