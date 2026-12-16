# GitLab REST API

This is yet another GitLab REST API client library.

## Install

The [Cap.GitLabRest package](https://www.nuget.org/packages/Cap.GitLabRest/) targets .NET 6. Run this from the directory containing your project file:

```sh
dotnet add package Cap.GitLabRest --version 1.1.0
```

See the [client source](GitLabRest/) and [test examples](GitLabRestTest/).

The integration tests use a live instance. Set `GITLAB_BASE_URL`, `GITLAB_PERSONAL_ACCESS_TOKEN` and `GITLAB_TESTPROJECT_ID` through your local environment for a dedicated test project. Keep the token out of source control.
