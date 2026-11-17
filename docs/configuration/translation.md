# Translating your plugin

## Local TS files

Without any translation platform, the TS files can be kept in the `i18n` folder of the plugin,
named `<i18n_resource_name>_<lang>.ts`, one for each language in `translation_languages`.

```bash
# extract the strings from the plugin into the TS files, and compile them into QM files
qgis-plugin-ci update-translation --compile
```

The TS files can then be translated with Qt Linguist.

When packaging or releasing, `--compile-all-ts` compiles the TS files and adds the QM files to the plugin archive:

```bash
qgis-plugin-ci package 1.0.0 --compile-all-ts
```

## Transifex

Transifex support is optional. Install it with:

```bash
pip install 'qgis-plugin-ci[transifex]'
```

This also installs PyQt, which provides `pylupdate`, used to extract the strings to translate.
If needed, set its path with `pylupdate_path` in the configuration.

```yaml
jobs:
  include:
    - stage: push-translation
      if: branch = main
      script: qgis-plugin-ci push-translation ${TX_TOKEN}

    - stage: deploy
      if: tag IS present
      script:
        - >
          qgis-plugin-ci release ${TRAVIS_TAG}
          --transifex-token ${TX_TOKEN}
          --github-token ${GH_TOKEN}
          --osgeo-username ${OSGEO_USERNAME}
          --osgeo-password ${OSGEO_PASSWORD}
```
