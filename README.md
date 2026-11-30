# Python package template [Pixi]

[Pixi](https://pixi.prefix.dev/latest/) manages packages in a broader sense and thus replaces `conda`. [uv](https://docs.astral.sh/uv/) is a replacement for `pip` for package management in Python. The alternative Python package template for uv can be found at [HKV-products-services/python_package_template_uv](https://github.com/HKV-products-services/python_package_template_uv). Depending on your needs, one is more suited than the other.

This template package contains core functionality for a Python package, developed to showcase and speed up the process of developing a Python package. This Python package template is developed by HKV, though it is heavily based on other open-source projects, and is published under the GNU GPL-3 license.

## Configuring the template (remove before publishing)

### Naming

The current package name is `python_package_template` and `# Python package template`. If you search for these in your IDE (e.g. VS Code), you can replace them with your own name.

### Pre-commit

This repo has an example pre-commit configuration in `.pre-commit-config.yaml`.
Depending on your needs, you might want to uncomment certain sections.
Let us know by creating an issue if we missed a useful pre-commit hook.
Use `pre-commit install --hook-type pre-commit --hook-type pre-push` to run pre-commit automatically.

### GitHub Tests

In the folder `.github` there are four workflows that run automatically.
You will need to adjust these depending on your needs.

### Pixi

Read below for more information on Pixi and a quick guide you can include in your project.

## Getting started

### Using install (in future)

Run `pip install python_package_template`.

### Developing with Pixi

To manage the environment, we use Pixi.

<details>
<summary>Windows</summary>

```powershell
iwr -useb https://pixi.sh/install.ps1 | iex
```

</details>

<details>
<summary>Linux/Mac</summary>

```bash
curl -fsSL https://pixi.sh/install.sh | bash
```

</details>

#### Installing

Install the Python environment with the `pixi` command in a terminal (e.g. PowerShell):

```bash
 cd ../python_package_template
 pixi install
```

The `pixi.lock` file specifies the exact packages, which are downloaded to the `.pixi` folder. You can use this environment for development and testing.

For questions about how to use this package, contact `dupuits@hkv.nl` or `haasnoot@hkv.nl`.
