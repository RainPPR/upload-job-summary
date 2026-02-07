# Upload Job Summary Action

A GitHub Action to easily upload file content to the GitHub Job Summary (`$GITHUB_STEP_SUMMARY`).

## Features

- **Flexible Input**: Supports various file extensions (e.g., `.md`, `.log`, `.txt`).
- **Overwrite or Append**: Choose to replace the existing summary or append content to the end.
- **High Compatibility**: Built as a composite action using `bash`, making it compatible with most runners and containers.

## Requirements

- **System**: Linux / Ubuntu (or Linux-based custom Docker images).
- **Environment**: GitHub Actions runner with `bash` available.

## Usage

### Parameters

| Name | Description | Required | Default |
| - | - | - | - |
| `path` | Relative path to the file content to be uploaded. | **Yes** | N/A |
| `overwrite` | Whether to overwrite the existing Job Summary. If `false`, content is appended with a trailing newline. | No | `false` |

### Examples

#### Basic Usage (Append)

```yaml
- name: Upload Lint Results
  uses: RainPPR/upload-job-summary@v1
  with:
    path: './lint.log'
```

#### Overwrite Existing Summary

```yaml
- name: Create New Job Summary
  uses: RainPPR/upload-job-summary@v1
  with:
    path: './report.md'
    overwrite: 'true'
```

#### Multi-step Summary

```yaml
- name: Add Step 1
  uses: RainPPR/upload-job-summary@v1
  with:
    path: './step1.md'

- name: Add Step 2
  uses: RainPPR/upload-job-summary@v1
  with:
    path: './step2.md'
```

## Maintenance Note

This project is maintained by a single individual. While I welcome bug reports and corrections, I am not actively seeking new feature requests or major functional additions due to limited bandwidth.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
