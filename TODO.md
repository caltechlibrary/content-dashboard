
# Action items

## Bugs

- [x] The static content isn't being handled correctly, looks like middleware is returning 400 errors for static content
- [ ] Router test bugs, the URL `http://localhost/...` are not correct in the test. They need to include the port the router is living on

## Next

- [ ] Move to datasetd's strict status codes in the next release (dataset v2.5.2 is released; dataset DR-0001,
  workspace DR-0020). Set `strict_status: true` in `content_dashboard_api.yaml` (the datasetd settings) once the
  client below is ready; nothing changes until then.
  - [ ] `ds-client.ts`: `postObject` is used as an upsert ("PUT silently no-ops on a key that doesn't exist yet").
    With strict on, a POST of a key that exists is `409` and writes nothing, and a PUT of a key that is missing is
    `404`. Make it "POST, then PUT on 409" (or PUT, then POST on 404), so a record that may not exist yet still saves.
  - [ ] `getObject` throws on `!res.ok`: with strict a missing key is a `404`, where datasetd 2.5.1 answered `200` and
    `{}`. Check each caller. `getAllObjects` skips keys whose fetch fails; a `404` is then a record that vanished
    between listing and reading, and any other failure should not be skipped silently.
  - [ ] Errors are now a JSON body, `{"error": {"status", "outcome", "message"}}`, and `writeObject` already logs the
    body: confirm what it shows. The router (`router/dataset.ts`) must pass the status and the body through.
  - [ ] Test against a datasetd 2.5.2 with strict on.

- [x] I'd like the dataset webservice to run on 8201 and the middleware (content-dashboard) to run on port 8200.
- [x] Rename content-dashboard-router to content-dashboard
- [x] Rename api-router.yaml to content_dashboard.yaml
- [x] Reference from `127.0.0.1` needs to be replaced with `localhost` by default
  - [x] The port for content-dashboard should be part of the content_dashboard.yaml configuration


## GitHub

- [ ] issue #3 Add logging for proxy services
      The middleware proxies to LibGuides API, I need to add logging so we can debug issues that crop up. It should log to standard out so we can view with journalctl when running in production.
- [ ] issue #4 Add logout button
      Request from user feedback. Not a high priority since the system does auto-logout.
