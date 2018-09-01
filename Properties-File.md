### Configuration

In your project's directory, create a file called: `src/main/resources/application.properties` with this following content:

```properties
github.api.url=https://api.github.com/
github.labels.path=path_to_your_github_labels_project
username=your_username
token=token
```

This project is using Github’s [Basic Authentication](https://developer.github.com/v3/auth/#basic-authentication) and requires your Github username and access token that you can generate from here: [Personal Access Token](https://github.com/settings/tokens).