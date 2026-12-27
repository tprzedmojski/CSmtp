# CSmtp

CSmtp is a small SMTP client class in C++. It was published on The Code Project, later with SSL/TLS support through
OpenSSL, in the article "[SMTP Client with SSL/TLS](http://www.codeproject.com/Articles/98355/SMTP-Client-with-SSL-TLS)". This repository keeps the releases that could still be found.

The files of a release are in `src/` with their checksums in `SHA256SUMS`.

## Authors

- Christopher W. Backen: the original class CFastSmtp
- Jakub Piwowarczyk: CSmtp
- John Tang: SSL/TLS support
- David Johns: PLAIN, CRAM-MD5 and DIGEST-MD5 authentication
- René Nyffenegger: base64
- RSA Data Security, Inc.: MD5; Mordechai T. Abzug: its C++ translation

The revision notes in `CSmtp.cpp` thank many more people for reports and fixes.

## Releases

| Tag | Date | Files come from | SHA-256 of the archive |
|---|---|---|---|
| `v1.8a` | 2010-07-15  | CodeProject archive, as kept in https://github.com/ninetalesfox/CSmtp (folder csmtp-ref) | `ec1e4d0aa2de617eefc58680b49772fb53f342b477f6fa1ea392b83afe7f2629` |
| `v1.8b` | 2010-07-15  | CodeProject archive, as kept in https://github.com/ninetalesfox/CSmtp (folder csmtp-ref) | `76c0a7703df3120ca28a2f7a9a80a29e91621620e819b228c7cb1ab5f3da38f6` |
| `v2.0` | 2011-06-23  | A copy in https://github.com/GHScan/DailyProjects (folder C++/SmtpLib/SmtpLib) | none |
| `v2.1` | 2012-03-26  | Original CodeProject archive `CSmtp_v2_1_ssl.zip` | `5569417833e1df29d173f5181a5222ca53777e696c4f46517cf987a8be915997` |
| `v2.3` | 2013-08-17  | Original CodeProject archive `CSmtp_v2_3_ssl.zip` | `2ba2fc7ef474e1f524348da943258c927688f7a50ef3ee02c97bdd5fe369e7ea` |
| `v2.4` | 2015-10-22  | CodeProject archive, as kept in https://github.com/ninetalesfox/CSmtp (folder csmtp-ref) | `4ab66aa51dae59289c805b5786168dac3975f1c77c7afcbcdee08a005543ef80` |

## Licence

CSmtp is published under The Code Project Open License (CPOL) 1.02, see [LICENSE](LICENSE). The base64 and MD5 code
have their own notices, see [NOTICES](NOTICES).
