# Lecture Hoarder Configuration

By default, Lecture Hoarder loads settings from the `lecture-hoarder-settings.yaml` file in your home directory.

However, the file location can be changed by supplying an additional command line argument:
```bash
python run.py settings-new.yaml # Load settings from "./settings-new.yaml"
```

In the settings file, these values can be configured:

| Setting | Default | Meaning |
| ------- | ------- | ------- |
| `auto_login` | `No` | If `Yes`, use the username and password from settings, otherwise ask the user at runtime |
| `username` | `""` | The username to use for auto login |
| `password` | `""` | The password to use for auto login |
| `base_dir` | `"~/Documents/Lectures"` | The base directory to save lectures to (remember to escape backslash characters on Windows) |
| `concurrent_downloads` | `4` | How many podcasts to download at the same time (increases speed) |
| `progress_bar_size` | `30` | The display length of progress bars |
| `exclude` | `""` | A case-sensitive regex expression, any course names matching this will be ignored |
| `login_service_url` | `"..."` | The URL of the login service |
| `video_service_base_url` | `"..."` | The base URL of the video service |