# Overview
Mainly implemented the multilingual function of printing related logs, with language files in JSON format. WebSocket Server automatically matches language files with local language information upon startup.
> The language folder path is usually the current path where the program runs when it does not contain root directory information

## How to use

The I18nResourcePath static property is used to specify the path of the language folder, which defaults to the i18n directory under the current running directory.
