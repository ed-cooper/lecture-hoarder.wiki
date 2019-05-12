# Lecture Hoarder Configuration

By default, Lecture Hoarder loads settings from the `settings.yaml` file.

However, the file location can be changed by supplying an additional command line argument:
```bash
python run.py settings-new.yaml # Load settings from "settings-new.yaml"
```

In the settings file, these values can be configured:

| Setting | Default | Meaning &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; |
| ------- | ------- | ------- |
| `auto_login` | `No` | If `Yes`, use the username and password from settings, otherwise ask the user at runtime |
| `username` | `""` | The username to use for auto login |
| `password` | `""` | The password to use for auto login |
| `base_dir` | `"~/Documents/Lectures"` | The base directory to save lectures to |
| `concurrent_downloads` | `4` | How many podcasts to download at the same time (Increases speed) |
| `progress_bar_size` | `30` | The display length of progress bars |
| `exclude` | `""` | A case-insentive regex expression, any course names matching this will be ignored |
| `login_service_url` | `"https://login.manchester.ac.uk/cas/login"` | The URL of the login service |
| `video_service_base_url` | `"https://video.manchester.ac.uk"` | The base URL of the video service |