# tomcatWarDeployer – Python 3 compatibility fixes

This repository contains a modified version of
[tomcatWarDeployer](https://github.com/mgeeky/tomcatWarDeployer)
by **Mariusz Banach / MGeeky**.

The original tool is a penetration testing utility for Apache Tomcat
that automates WAR deployment and JSP backdoor invocation.

## Original work

- **Author:** Mariusz Banach / MGeeky
- **Original repository:** https://github.com/mgeeky/tomcatWarDeployer
- **License:** GPL-3.0 (the same license applies to this modified version)

## Changes made in this repository

This version fixes Python 3 compatibility issues that prevented the
script from running on modern Python interpreters:

- Decode `bytes` responses to `str` before regex and string checks
  (`browseToManager`, `invokeApplication`, `recvall`, `execcmd`).
- Encode commands to `bytes` before sending them over sockets
  (`issueCommand`).
- Correct the `-R` / `--remove` option so it accepts an `APPNAME`
  argument instead of being a boolean flag.
- Add `browser.links()` fallback for Tomcat 7+ manager pages where
  undeploy actions are links rather than forms.

## License

This modified version is distributed under the **GNU General Public
License v3.0**, the same license as the original project. See the
`LICENSE` file for details.

## Disclaimer

This tool is intended for authorized security testing and educational
purposes only. Do not use it against systems you do not own or have
explicit permission to test.
