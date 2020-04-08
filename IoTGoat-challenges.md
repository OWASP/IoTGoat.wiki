# Challenges

Listed below are vulnerability challenges included in IoTGoat. If a crucial challenge is missing, please reach out to the project leaders, file an issue, or submit a pull request. As new challenges and vulnerabilities are introduced, this page will be updated. For assistance, follow OWASP methodologies and testing guides such as the [Firmware Security Testing Methodology](https://scriptingxss.gitbook.io/firmware-security-testing-methodology/) and [Web Security Testing Guide](https://github.com/OWASP/wstg/tree/master/document). 

No 1: Weak, Guessable, or Hardcoded Passwords:

- [x] Hardcoded user credentials compiled into firmware. 

No 2: Insecure Network Services:
- [x] Vulnerable miniupnp configuration allowing unauthorized devices permission to modify network configurations such as firewall rules. This attack can be demonstrated using the [Miranda tool](https://tools.kali.org/information-gathering/miranda)
- [x] Legacy network services listening upon start up. 
- [x] Dnsmasq is vulnerable to heap and stack overflows. See [Dnsmasq setup instructions](https://github.com/OWASP/IoTGoat/wiki/Dnsmasq-exercise-setup).

No 3: Insecure Ecosystem Interfaces:

- [x] A "secret" developer diagnostics page not directly accessible and exposes shell access to users. 
- [x] Persistent backdoor daemon configured to run during start up. 
- [x] Multiple cross-site scripting (XSS) vulnerabilities. 

No 4: Lack of Secure Update Mechanism:
- [x] Insecure package update configuration defaults including CVE-2020-7982.
- [ ] Insecure firmware over the air update system.

No 5: Use of Insecure or Outdated Components:
- [x] Several insecure and outdated software components with CVEs such as Dnsmasq, pppd, Linux Kernel, BusyBox, wpa_supplicant, and more.

No 6: Insufficient Privacy Protection:
- [x] PII data captured and stored insecurely. 

No 7: Insecure Data Transfer and Storage:
- [x] Improperly configured encryption settings enabled.

No 8: Lack of Device Management:
- [x] System logs, monitoring, or auditing capabilities are not enabled.

No 9: Insecure Default Settings:
- [x] Many included in IoTGoat such as missing secure headers to prevent framing as well as CSRF protections on sensitive requests. 

No 10: Lack of Physical Hardening:
- [ ] **Hardware challenges will be introduced in future versions of IoTGoat.** 
