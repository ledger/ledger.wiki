This is a plugin to do syntax highlighting for Ledger files on the [Sublime Text](http://www.sublimetext.com/) editor. It is a TextMate-style syntax file so it should work on all editors that understand that: TextMate, Sublime Text and RubyMine all work.

These files are written in XML, but it's easier to write them in JSON as described on [this page](http://docs.sublimetext.info/en/sublime-text-3/extensibility/syntaxdefs.html) and use a plugin to translate them to XML.

If you don't want to modify the plugin then you can just download the translated XML and save it as `Ledger.tmLanguage`, drop it into the `Packages/User` directory and then restart the editor. On my Mac, that directory is located here: `~/Library/Application Support/Sublime Text 2/Packages/User`. If you want to make changes to the plugin then you can find the JSON from which the plugin is generated below.

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple Computer//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>fileTypes</key>
	<array>
		<string>ldg</string>
		<string>ledger</string>
		<string>ldgr</string>
	</array>
	<key>name</key>
	<string>Ledger</string>
	<key>patterns</key>
	<array>
		<dict>
			<key>captures</key>
			<dict>
				<key>1</key>
				<dict>
					<key>name</key>
					<string>comment.line</string>
				</dict>
			</dict>
			<key>match</key>
			<string>^(([;#|*%]|\s+;).*)$</string>
		</dict>
		<dict>
			<key>captures</key>
			<dict>
				<key>1</key>
				<dict>
					<key>name</key>
					<string>string.other.date</string>
				</dict>
				<key>2</key>
				<dict>
					<key>name</key>
					<string>punctuation.separator</string>
				</dict>
				<key>3</key>
				<dict>
					<key>name</key>
					<string>string.other.edate</string>
				</dict>
				<key>4</key>
				<dict>
					<key>name</key>
					<string>constant.other</string>
				</dict>
				<key>5</key>
				<dict>
					<key>name</key>
					<string>comment</string>
				</dict>
				<key>6</key>
				<dict>
					<key>name</key>
					<string>markup.quote</string>
				</dict>
				<key>7</key>
				<dict>
					<key>name</key>
					<string>comment</string>
				</dict>
			</dict>
			<key>match</key>
			<string>^(\d{4}[/-]\d{2}[/-]\d{2})(=)?(\d{4}[/-]\d{2}[/-]\d{2})?(\s+[*!])?(\s+\([^)]+\))?\s+([^;]+)(\s;.*)?$</string>
		</dict>
		<dict>
			<key>begin</key>
			<string>^\s+([()\[\]\w\:\s_-]+)\s+(=\s*)?([^;@]+)?(\s*@[^;]+)?</string>
			<key>beginCaptures</key>
			<dict>
				<key>1</key>
				<dict>
					<key>name</key>
					<string>markup.bold.account</string>
				</dict>
				<key>2</key>
				<dict>
					<key>name</key>
					<string>markup.heading</string>
				</dict>
				<key>3</key>
				<dict>
					<key>name</key>
					<string>variable.other.amount</string>
				</dict>
				<key>4</key>
				<dict>
					<key>name</key>
					<string>markup.quote</string>
				</dict>
			</dict>
			<key>end</key>
			<string>$</string>
			<key>patterns</key>
			<array>
				<dict>
					<key>begin</key>
					<string>;</string>
					<key>end</key>
					<string>$</string>
					<key>name</key>
					<string>comment</string>
					<key>patterns</key>
					<array>
						<dict>
							<key>captures</key>
							<dict>
								<key>1</key>
								<dict>
									<key>name</key>
									<string>markup.quote</string>
								</dict>
							</dict>
							<key>comment</key>
							<string>tag</string>
							<key>match</key>
							<string>(:[^ :][^:]*)</string>
						</dict>
						<dict>
							<key>captures</key>
							<dict>
								<key>1</key>
								<dict>
									<key>name</key>
									<string>markup.quote</string>
								</dict>
							</dict>
							<key>comment</key>
							<string>tag</string>
							<key>match</key>
							<string>(\w+::?)</string>
						</dict>
					</array>
				</dict>
			</array>
		</dict>
		<dict>
			<key>captures</key>
			<dict>
				<key>1</key>
				<dict>
					<key>name</key>
					<string>keyword.control</string>
				</dict>
				<key>2</key>
				<dict>
					<key>name</key>
					<string>constant.other</string>
				</dict>
			</dict>
			<key>match</key>
			<string>^(!\w+)(.*)$</string>
		</dict>
		<dict>
			<key>captures</key>
			<dict>
				<key>1</key>
				<dict>
					<key>name</key>
					<string>keyword.other</string>
				</dict>
			</dict>
			<key>match</key>
			<string>^(\S+).*$</string>
		</dict>
		<dict>
			<key>captures</key>
			<dict>
				<key>1</key>
				<dict>
					<key>name</key>
					<string>punctuation.section.period</string>
				</dict>
				<key>2</key>
				<dict>
					<key>name</key>
					<string>constant.other.expression</string>
				</dict>
			</dict>
			<key>match</key>
			<string>^(~)\s(.*?)$</string>
		</dict>
		<dict>
			<key>captures</key>
			<dict>
				<key>1</key>
				<dict>
					<key>name</key>
					<string>punctuation.section.automated</string>
				</dict>
				<key>2</key>
				<dict>
					<key>name</key>
					<string>string.regexp.expression</string>
				</dict>
			</dict>
			<key>match</key>
			<string>^(=)\s(.*?)$</string>
		</dict>
	</array>
	<key>scopeName</key>
	<string>source.ledger</string>
	<key>uuid</key>
	<string>806052d8-c579-43e0-918e-02ba9033b149</string>
</dict>
</plist>
```

Here's the JSON source, you only need that if you want to improve it and compile it yourself:

``` JSON
{ "name": "Ledger",
  "scopeName": "source.ledger",
  "fileTypes": ["ldg","ledger","ldgr"],
  "patterns": [
    {
      "match": "^(([;#|*%]|\\s+;).*)$",
      "captures": {
        "1": { "name": "comment.line" }
      }
    },
    {
      "match": "^(\\d{4}[/-]\\d{2}[/-]\\d{2})(=)?(\\d{4}[/-]\\d{2}[/-]\\d{2})?(\\s+[*!])?(\\s+\\([^)]+\\))?\\s+([^;]+)(\\s;.*)?$",
      "captures": {
        "1": { "name": "string.other.date"},
        "2": { "name": "punctuation.separator" },
        "3": { "name": "string.other.edate"},
        "4": { "name": "constant.other" },
        "5": { "name": "comment" },
        "6": { "name": "markup.quote" },
        "7": { "name": "comment" }
      }
    },
    {
      "begin": "^\\s+([()\\[\\]\\w\\:\\s_-]+)\\s+(=\\s*)?([^;@]+)?(\\s*@[^;]+)?",
      "beginCaptures": {
        "1": { "name": "markup.bold.account"},
        "2": { "name": "markup.heading" },
        "3": { "name": "variable.other.amount" },
        "4": { "name": "markup.quote" }
      },
      "end": "$",
      "patterns": [
        {
          "name": "comment",
          "begin": ";",
          "end": "$",
          "patterns": [
            {
              "match": "(:[^ :][^:]*)",
              "comment": "tag",
              "captures": {
                "1": { "name": "markup.quote" }
              }
            },
            {
              "match": "(\\w+::?)",
              "comment": "tag",
              "captures": {
                "1": { "name": "markup.quote" }
              }
            }
          ]
        }
      ]
    },
    {
      "match": "^(!\\w+)(.*)$",
      "captures": {
        "1": { "name": "keyword.control" },
        "2": { "name": "constant.other" }
      }
    },
    {
      "match": "^(\\S+).*$",
      "captures": {
        "1": { "name": "keyword.other" }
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
```