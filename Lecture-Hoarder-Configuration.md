# Lecture Hoarder Configuration

When Lecture Hoarder is ran, it searches for a `lecture-hoarder-settings.yaml` file in your home directory.

If it exists, Lecture Hoarder will attempt to load settings from it.

You can also specify a custom settings file location by supplying an additional command line argument:
```bash
python lecturehoarder settings-new.yaml # Load settings from "./settings-new.yaml"
```

The table below shows all the possible configuration values.

Because Lecture Hoarder already contains default values for each setting, all settings are optional.

| Setting | Default | Meaning |
| ------- | ------- | ------- |
| `auto_login` | `No` | If `Yes`, use the username and password from settings, otherwise ask the user at runtime |
| `username` | `""` | The username to use for auto login |
| `password` | `""` | The password to use for auto login |
| `base_dir` | `"~/Documents/Lectures"` | The base directory to save lectures to (remember to escape backslash characters on Windows) |
| `concurrent_downloads` | `4` | How many podcasts to download at the same time (increases speed) |
| `progress_bar_size` | `30` | The display length of progress bars |
| `exclude` | `""` | A case-sensitive regex expression, any course names matching this will be ignored |

## Example Configuration Files
### Default Settings
This file explicitly sets all the default setting values.

```yaml
auto_login: No
username: ""
password: ""
base_dir: "~/Documents/Lectures"
concurrent_downloads: 4
progress_bar_size: 30
exclude: ""
```

### Username and Password given
This file will automatically log in with username "my_username" and password "my_password" - useful for automated scripts.

```yaml
auto_login: Yes
username: "my_username"
password: "my_password"
```

### Ignore 2 courses
The exclude string will not download podcasts for the courses COMP10120 and COMP16121.

```yaml
exclude: "COMP10120|COMP16121"
```

### Ignore Year 1 Courses
The exclude string below matches course names like COMP10120 (any course where the first digit is a 1). This causes all year 1 podcasts to not be downloaded.

```yaml
exclude: "[A-Z]+1"
```