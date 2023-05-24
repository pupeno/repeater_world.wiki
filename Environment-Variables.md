These are all the environment variables that control the behavior of the app. Some are relevant while develop, some only while deployed. No secrets are kept on the repository, not even encrypted ones, and all configuration is performed with environment variables.

* `DATABASE_URL`: the full database url with credentials to connect to, only used in production.
* `GOOGLE_MAPS_API_KEY`: API key to access Google Maps: https://developers.google.com/maps/documentation/javascript/get-api-key
* `ALLOW_SAMPLE_DATA_GENERATION`: if it's `"true"`, [generating sample data is allowed in production environments](https://github.com/flexpointtech/repeater_world/blob/be50bf08c38ee5efd441e504f50e6b619b6913cd/lib/sample_data_generator.rb#L99) (only for staging and not proper production).
* `DELIVER_EMAILS`: if it's `"true"` emails [will be delivered normally](https://github.com/flexpointtech/repeater_world/blob/be50bf08c38ee5efd441e504f50e6b619b6913cd/config/initializers/mail_safe.rb#L40), if not, the headers will be re-written to be delivered to `SAFE_EMAIL_DEST`.
* `SAFE_EMAIL_DEST`: email address used in staging, review apps, dev, etc. that should receive emails when we are avoiding sending them to real users.
* `GOOGLE_ANALYTICS_ID`: the ID of the Google Analytics stream. When absent, Google Analytics is not loaded (good for dev, testing, staging).
* `FATHOM_ID`: the id to report analytics to Fathom. It's presence enables fathom.
* `SENTRY_DSN`: the DSN (aka key) for talking to Sentry for the backend end.
* `SENTRY_DSN_FE`: the DSN (aka key) for talking to Sentry for the front end.
* `POSTMARK_API_TOKEN`: token to send emails through [Postmark](https://postmarkapp.com/).

## Defined by third parties and used

These are [defined by render.com](https://render.com/docs/environment-variables):
* `IS_PULL_REQUEST`: "true" if it's a pull request, that is, a review app.
* `RENDER`: "true" if the application is running in render.com.
* `RENDER_SERVICE_NAME`: the name of the service in render.com, this could be web, or queue or background job or something like that.

These are [defined by github actions](https://docs.github.com/en/actions/learn-github-actions/environment-variables):
* `CI`: always "true" while running in Github actions.

These are [defined by Heroku](https://devcenter.heroku.com/articles/dyno-metadata):
* `HEROKU_RELEASE_VERSION`: version number set by Heroku.
* `HEROKU_APP_NAME`: application name set by Heroku.