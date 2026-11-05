---
description: Tools on REMnux for parsing email messages and extracting their attachments, including msg-extractor, msgconvert, mail-parser, and emldump.py.
---

# Email Messages

## msg-extractor

Extract emails and attachments from MSG files.

**Website**: [https://github.com/TeamMsgExtractor/msg-extractor](https://github.com/TeamMsgExtractor/msg-extractor)\
**Author**: [https://github.com/TeamMsgExtractor/msg-extractor#credits](https://github.com/TeamMsgExtractor/msg-extractor#credits)\
**License**: GNU General Public License v3.0: [https://github.com/TeamMsgExtractor/msg-extractor/blob/master/LICENSE.txt](https://github.com/TeamMsgExtractor/msg-extractor/blob/master/LICENSE.txt)\
**Available on**: Intel/AMD (amd64) and ARM (arm64)\
**Notes**: extract_msg\
**State File**: [remnux.python3-packages.msg-extractor](https://github.com/REMnux/salt-states/blob/master/remnux/python3-packages/msg-extractor.sls)

## msgconvert

Convert MSG files to MBOX files.

**Website**: [https://www.matijs.net/software/msgconv/](https://www.matijs.net/software/msgconv/)\
**Author**: Matijs van Zuijlen\
**License**: "Free software; you can redistribute it and/or modify it under the same terms as Perl itself": [https://github.com/mvz/email-outlook-message-perl/blob/master/README](https://github.com/mvz/email-outlook-message-perl/blob/master/README)\
**Available on**: Intel/AMD (amd64) and ARM (arm64)\
**State File**: [remnux.packages.libemail-outlook-message-perl](https://github.com/REMnux/salt-states/blob/master/remnux/packages/libemail-outlook-message-perl.sls)

## mail-parser

Parse raw SMTP and .MSG email messages and generate a parsed object from them.

**Website**: [https://github.com/SpamScope/mail-parser](https://github.com/SpamScope/mail-parser)\
**Author**: Fedele Mantuano: [https://x.com/fedelemantuano](https://x.com/fedelemantuano)\
**License**: Apache License 2.0: [https://github.com/SpamScope/mail-parser/blob/develop/LICENSE.txt](https://github.com/SpamScope/mail-parser/blob/develop/LICENSE.txt)\
**Available on**: Intel/AMD (amd64) and ARM (arm64)\
**Notes**: Run the tool using command `mailparser`\
**State File**: [remnux.python3-packages.mail-parser](https://github.com/REMnux/salt-states/blob/master/remnux/python3-packages/mail-parser.sls)

## emldump.py

Parse and analyze EML files.

**Website**: [https://blog.didierstevens.com/2020/11/29/update-emldump-py-version-0-0-11/](https://blog.didierstevens.com/2020/11/29/update-emldump-py-version-0-0-11/)\
**Author**: Didier Stevens: [https://x.com/DidierStevens](https://x.com/DidierStevens)\
**License**: Public Domain\
**Available on**: Intel/AMD (amd64) and ARM (arm64)\
**State File**: [remnux.scripts.didier-stevens-scripts](https://github.com/REMnux/salt-states/blob/master/remnux/scripts/didier-stevens-scripts.sls)
