The [Sublime Text](http://www.sublimetext.com/) editor has TextMate-style syntax files which can be used to identify the parts of a source file for the purposes of syntax highlighting, context-sensitive snippet expansion, etc.

These files are written in XML, but it's easier to write them in JSON as described on [this page](http://sublimetext.info/docs/en/extensibility/syntaxdefs.html) and use a plugin to translate them to XML.

Here's the JSON for a simple syntax file for Ledger journals. This and its translated XML need to be put in your `Packages/User` directory.  On my Mac, that is `~/Library/Application Support/Sublime Text 2/Packages/User`.

    { "name": "Ledger",
      "scopeName": "source.ledger", 
      "fileTypes": ["ldg","ledger","ldgr"], 
      "patterns": [
        {
          "match": "^\\s*(;.*)$",
          "captures": {
            "1": { "name": "comment.line" }
          }
        },
        {
            "match": "^(\\d{4}[/-]\\d{2}[/-]\\d{2})([=]?)(\\d{4}[/-]\\d{2}[/-]\\d{2})?\\s+(.+)$",
            "captures": {
              "1": { "name": "string.other.date"},
              "2": { "name": "punctuation.separator" },
              "3": { "name": "string.other.edate"},
              "4": { "name": "markup.italic.desc" }
            }
        },
        {
            "match": "^\\s+([\\(\\)\\w\\:\\s\\_\\-]+)\\s+([-$£¥฿¢₡₢₣₤₥₦₧₨₩₪₫€₭₮₯¤₠₰₱\\d\\.\\,\\_]+.*)$",
            "captures": {
              "1": { "name": "markup.bold.account"},
              "2": { "name": "variable.other.amount" }
            }
        },
        {
            "match": "^\\s+([\\(\\)\\w\\:\\s\\_\\-]+)\\s+$",
            "name": "markup.bold.account"
        },
        {
            "match": "^(!\\w+)(.*)$",
            "captures": {
              "1": { "name": "keyword.control" },
              "2": { "name": "constant.other" }
            }
        },
        {
            "match": "^([YPNDCiobh]).*$",
            "captures": {
              "1": { "name": "keyword.other" },
              "2": { "name": "constant.other" }
            }
        },
        {
          "match": "^(~)\\s(.*?)$",
          "captures": {
              "1": { "name": "punctuation.section.period" },
              "2": { "name": "constant.other.expression" }
          }
        },
        {
          "match": "^(=)\\s(.*?)$",
          "captures": {
              "1": { "name": "punctuation.section.automated" },
              "2": { "name": "string.regexp.expression" }
          }
        }
      ],
      "uuid": "806052d8-c579-43e0-918e-02ba9033b149"
    }
