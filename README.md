# Citrix Experience Insights metadata

This repository contains metadata for Citrix Experience Insights. The Config &
Support tool of Citrix Experience Insights reads it.

Citrix maintains these files in a different repository and publishes them here
automatically. Each publication replaces all files in this repository. Thus, a
change that you make directly in this repository does not stay.

## Files

| File                                  | Content                                                                                                                                    |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `configuration-templates.json`        | The configuration template list. It gives the download address of the configuration template and the documentation links for each release. |
| `configuration-templates.schema.json` | The JSON Schema of the configuration template list.                                                                                        |
| `README.md`                           | This description.                                                                                                                          |

## Configuration template list

The Config & Support tool does not include a configuration template. When you
start a new configuration or open a configuration, the tool reads
`configuration-templates.json` from the `main` branch of this repository. Then
it downloads the configuration template for its release. Thus, Citrix can update
a template without a new release of the tool.

The list also gives the links from the tool to the Citrix documentation. Thus,
Citrix can move a documentation page without a new release of the tool. If you
open a documentation link before the tool has read the list, the tool reads the
list first.

If the tool cannot read the list, or if the list gives no usable template, the
tool downloads the template directly from the
[citrix/CEI-configuration](https://github.com/citrix/CEI-configuration)
repository.

### Format

```json
{
  "$schema": "./configuration-templates.schema.json",
  "schema_version": 1,
  "configuration_templates": {
    "9.0": {
      "full_template": {
        "url": "https://raw.githubusercontent.com/citrix/CEI-configuration/version/9.0/config-dist/configuration.zip",
        "sha256": "<SHA-256 checksum of the archive, as hexadecimal text>",
        "size": 316918
      },
      "without_sigma": {
        "url": "https://raw.githubusercontent.com/citrix/CEI-configuration/version/9.0/config-dist/configuration-without-sigma-rules.zip"
      }
    }
  },
  "documentation_links": {
    "9.0": {
      "home": "https://docs.citrix.com/us/en/citrix-experience-insights/current-release/current-release.html"
    }
  }
}
```

The list has these keys:

- `$schema`: Optional. The name of the schema file. Editors use it to check the
  list.
- `schema_version`: The version of the format. The current version is `1`. The
  version changes only for a change that older versions of the tool cannot read.
  The tool ignores a list with a version that it does not know.
- `configuration_templates`: The templates for each release. The key is the
  release as `major.minor`, for example `9.0`. The tool uses the template of its
  own release. If the list has no template for that release, the tool uses the
  newest earlier release of the same major version. For example, the tool of
  release 9.1 uses the 9.0 template. The tool never uses the template of a newer
  release.

Each release has one or more variants:

- `full_template`: Required. The complete template, with the Sigma threat
  detection rules. New configurations start from this template.
- `without_sigma`: Optional. The same template without the Sigma rules. The tool
  does not use this variant at this time.

Each variant has these keys:

- `url`: Required. The download address of the archive.
  - For `full_template`, the address must be
    `https://raw.githubusercontent.com/citrix/CEI-configuration/version/<release>/config-dist/configuration.zip`,
    where `<release>` is the release key. The tool does not use a different
    address.
  - The server must send the archive directly, without a redirect.
  - The server must send the header `Access-Control-Allow-Origin: *`.
  - The archive must not be larger than 64 MiB.
- `sha256`: Optional. The SHA-256 checksum of the archive, as hexadecimal text.
  If the downloaded archive has a different checksum, the tool does not use it.
- `size`: Optional. The size of the archive in bytes. If the downloaded archive
  has a different size, the tool does not use it.

### Documentation links

`documentation_links` is optional. It gives the documentation links for each
release. The key is the release as `major.minor`. The tool uses its own release.
If the list has no links for that release, the tool uses the newest earlier
release, also of an earlier major version. For example, the tool of release 10.0
uses the 9.0 links until the list has links for 10.0. The tool never uses the
links of a newer release.

Each release gives the address of each link by link name, for example `home`
for the start page of the documentation.
`configuration-templates.schema.json` lists all link names. Each address must be
an HTTPS page on `docs.citrix.com` or `stage-docs.citrix.com`. Write the scheme
and the site name in lowercase, and put a `/` after the site name. The tool
opens no other site. If the list gives no usable address for a link, the tool opens the
address that it includes.

The tool ignores keys that it does not know, and it skips entries that it cannot
use. Thus, Citrix can add releases, variants, and keys without a new format
version.
