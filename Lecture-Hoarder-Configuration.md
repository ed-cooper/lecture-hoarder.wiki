# Lecture Hoarder Configuration

Settings are exposed in the `settings.yaml` file.

The values are as follows:

| Setting | Default | Meaning |
| ------- | ------- | ------- |
| `auto_login` | `No` | If `Yes`, use the username and password from settings, otherwise ask the user at runtime |
| `username` | `""` | The username to use for auto login |
| `password` | `""` | The password to use for auto login |
| `base_dir` | `"~/Documents/Lectures"` | The base directory to save lectures to |
| `concurrent_downloads` | `4` | How many podcasts to download at the same time (Increases speed) |
| `progress_bar_size` | `30` | The display length of progress bars |
| `login_service_url` | `"https://login.manchester.ac.uk/cas/login"` | The URL of the login service |
| `video_service_base_url` | `"https://video.manchester.ac.uk"` | The base URL of the video service |