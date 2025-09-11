# cronnow

Let's Run Your Cron Job Now!

**cronnow** is an interactive command-line tool that brings your cron jobs to life on demand. With an intuitive fuzzy finder interface, you can effortlessly browse, select, and execute cron jobs directly from your crontab, making job testing and debugging a breeze.

## Features

- **Interactive Selection:** Quickly find and select the desired cron job using a smart fuzzy finder.
- **Batch Execution:** Execute all cron jobs sequentially with the `-a` flag.
- **Parallel Execution:** Execute all cron jobs asynchronously in parallel with the `--all-async` flag.
- **Flexible Cron Input:** Automatically reads your current crontab or a user-specified file.
- **Environment Variable Handling:** Automatically sets and expands environment variables defined in your crontab.
- **Safe Execution:** Review the command before execution or skip confirmation with the `-y` flag for non-interactive usage.

![画面収録 2025-03-19 23](https://github.com/user-attachments/assets/9dfc02ce-8927-4b20-9b4f-bdeb3b1e72eb)


## Installation

Ensure you have [Go](https://golang.org/) installed. Then, you can install **cronnow** via:

```sh
go get github.com/enoatu/cronnow
```

Or clone the repository and build manually:

```sh
git clone https://github.com/enoatu/cronnow.git
cd cronnow
go build -o cronnow
```

or use [mise en place](https://mise.jdx.dev/) to install the tool:

```sh
mise settings experimental=true
mise use -g go go:github.com/enoatu/cronnow
```

Note: The above command will install go if it's not already installed.

## Usage

Launch **cronnow** to interactively select and execute cron jobs:

```sh
cronnow
```

### Options

- **`-f, --file FILE`**  
  Specify a crontab file instead of using the output of `crontab -l`.

- **`-y, --yes`**  
  Automatically execute the selected cron job without prompting for confirmation.

- **`-a, --all`**  
  Execute all cron jobs sequentially without interactive selection.

- **`--all-async`**  
  Execute all cron jobs asynchronously in parallel. Cannot be used with `-a`/`--all`.

- **`-h, --help`**  
  Display the help message.

- **`-d, --debug`**  
  Enable debug mode to show OS detection and other debugging information.

### Usage Examples

Run a job from a specific file without confirmation:

```sh
cronnow -f path/to/crontab -y
# or using long options
cronnow --file path/to/crontab --yes
```

Execute all cron jobs sequentially:

```sh
cronnow -a
# or using long option
cronnow --all
```

Execute all cron jobs asynchronously in parallel:

```sh
cronnow --all-async
```

Execute all jobs from a specific file:

```sh
cronnow -f path/to/crontab -a
# or using long options
cronnow --file path/to/crontab --all
```

Execute all jobs from a specific file asynchronously:

```sh
cronnow -f path/to/crontab --all-async
# or using long option for file
cronnow --file path/to/crontab --all-async
```

Debug mode to see OS detection:

```sh
cronnow -d
# or using long option
cronnow --debug
```

## How It Works

1. **Parsing the Crontab:**  
   The tool reads your crontab, separating environment variable definitions from cron job entries.

2. **Fuzzy Finder Interface:**  
   It then leverages a fuzzy finder to allow you to easily pick a job from the list.

3. **Command Preparation:**  
   After selecting a job, **cronnow** expands any environment variables in the command line and prepares it for execution.

4. **Execution:**  
   The command is executed in bash (or your shell of choice), giving you a familiar execution environment.

## Contributing

Contributions, issues, and feature requests are very welcome! Check out the [issues page](https://github.com/enoatu/cronnow/issues) if you have any questions or ideas.

## License

This project is licensed under the MIT License.

---

Experience your cron jobs like never before—execute them on your terms, whenever you need them, with **cronnow**!

Feel free to modify and enhance this README to best suit your project's style and vision. Enjoy coding!
