These are all the environment variables that control the behavior of the app. Some are relevant while develop, some only while deployed. No secrets are kept on the repository, not even encrypted ones, and all configuration is performed with environment variables.

* `DATABASE_URL`: the full database url with credentials to connect to, only used in production.
* `ALLOW_SAMPLE_DATA_GENERATION`: if it's `"true"`, generating sample data is allowed, something that blanks the database first. This should never be turned on in prod.
* `DELIVER_EMAILS`: if it's `"true"` emails will be delivered normally, if not, the headers will be re-written to be delivered to `SAFE_EMAIL_DEST`.
* `SAFE_EMAIL_DEST`: email address used in staging, review apps, dev, etc. that should receive emails when we are avoiding sending them to real users.
* `GOOGLE_ANALYTICS_ID`: the ID of the Google Analytics stream. When absent, Google Analytics is not loaded (good for dev, testing, staging).
* `FATHOM_ID`: the id to report analytics to Fathom. It's presence enables fathom.
* `HELPSCOUT_BEACON_ID`: the id of the HelpScout beacon (the chat bubble). It's presence enables the beacon.
* `SENTRY_DSN`: the DSN (aka key) for talking to Sentry for the backend end.
* `SENTRY_DSN_FE`: the DSN (aka key) for talking to Sentry for the front end.

## Defined by third parties and used

These are [defined by render.com](https://render.com/docs/environment-variables):

* `IS_PULL_REQUEST`: "true" if it's a pull request, that is, a review app.
* `RENDER`: "true" if the application is running in render.com.
* `RENDER_SERVICE_NAME`: the name of the service in render.com, this could be web, or queue or background job or something like that.

These are [defined by github actions](https://docs.github.com/en/actions/learn-github-actions/environment-variables):
* `CI`: always "true" while running in Github actions.

These are [defined by Heroku](https://devcenter.heroku.com/articles/dyno-metadata):
* `HEROKU_RELEASE_VERSION`: version number set by Heroku, it's used by Sentry (at least).
* `HEROKU_APP_NAME`: application name set by Heroku, it's used by Sentry (at least).