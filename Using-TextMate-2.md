[TextMate 2](https://github.com/textmate/textmate) is an open-source text editor for OS X. Pre-built binaries are available at https://github.com/textmate/textmate/downloads.

A TextMate bundle for Ledger 3 is available at https://github.com/lifepillar/Ledger.tmbundle.

### Installation

Open the Terminal and type the following:

    cd ~/Library/Application Support/
    mkdir -p Avian/Pristine\ Copy/Bundles
    cd Avian/Pristine\ Copy/Bundles
    git clone git@github.com:lifepillar/Ledger.tmbundle.git

Re-open TextMate.

### Basic Usage

The bundle provides a couple of tab triggers (see http://manual.macromates.com/en/bundles#tab_triggers) to speed up the process of entering data. To enter a new transaction, position the cursor at the beginning of a line and type `t` followed by `tab`. To enter a new posting, type `p` followed by `tab`. After expansion, you may press `tab` or `shift-tab` to move between the fields.

To enter a transaction similar to one that you have already written, type some text, select it and press `cmd-ctrl-E`. The text will be magically replaced by a prototype transaction “matching” the text (this is just a front-end for the `ledger entry` command).
