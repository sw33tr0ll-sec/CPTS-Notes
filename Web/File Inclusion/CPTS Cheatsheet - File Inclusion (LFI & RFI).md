---
module: Web
category: cheatsheet
os: [linux]
tags:
  - cpts
  - web
  - file-inclusion
  - lfi
  - rfi
  - php
  - path-traversal
---

# File Inclusion (LFI & RFI) Cheatsheet

Quick reference for identifying, testing, and escalating local/remote file inclusion vulnerabilities in web applications, including path traversal, filter bypasses, PHP wrappers, and discovery workflows.

## 1. File Inclusion Functions & Capabilities

| Language / Function            | Read Content       | Execute Code       | Remote URL Support       |
| ------------------------------ | ------------------ | ------------------ | ------------------------ |
| **PHP**                        |                    |                    |                          |
| `include()` / `include_once()` | ✅                  | ✅                  | ✅*                       |
| `require()` / `require_once()` | ✅                  | ✅                  | ✅*                       |
| `file_get_contents()`          | ✅                  | ❌                  | ✅*                       |
| `fopen()` / `file()`           | ✅                  | ❌                  | Depends on configuration |
| **Node.js**                    |                    |                    |                          |
| `fs.readFile()`                | ✅                  | ❌                  | ❌                        |
| `res.sendFile()`               | ✅                  | ❌                  | ❌                        |
| `res.render()`                 | Template-dependent | Template-dependent | ❌                        |
| **Java**                       |                    |                    |                          |
| JSP `include` directive        | ✅                  | Template-dependent | ❌                        |
| `import`                       | N/A                | N/A                | N/A                      |
| **ASP.NET / .NET**             |                    |                    |                          |
| `@Html.Partial()`              | ✅                  | Template-dependent | ❌                        |
| `Response.WriteFile()`         | ✅                  | ❌                  | ❌                        |

> [!note]
> Actual behavior depends on the language, framework, configuration, and implementation (this is only a partial list). In PHP, remote URL inclusion generally requires `allow_url_include` to be enabled. `require()` supports remote URLs under the same relevant configuration conditions as `include()`.

---

## 2. Basic LFI & Path Traversal

### Basic Parameter Inclusion

Normal request:

```text
http://example.com/?language=about.php
```

Path traversal test:

```text
http://example.com/?language=../../../../etc/passwd
```

### Relative Path Inclusion

Example PHP code:

```php
include("./languages/" . $_GET['language']);
```

Potential test input:

```text
../../../../etc/passwd
```

The number of `../` sequences required depends on the application's working directory and the target file's location.

### Filename Prefix Handling

Example:

```php
include("lang_" . $_GET['language']);
```

The application prepends `lang_` to the supplied filename.

During an authorized test, determine whether the prefix can be bypassed using path separators or whether input validation prevents traversal.

---

## 3. Extension & Prefix Bypasses

### Appended Extensions

Example:

```php
include($_GET['language'] . ".php");
```

The application appends `.php` to the user-controlled value.

When testing, check whether the application restricts file paths to an allowlist, canonicalizes paths, or validates the final resolved filename.

### Historical PHP Techniques

- **Null byte injection:** Older PHP versions (before PHP 5.3.4) could interpret `%00` as a string terminator in certain filesystem operations. This is a legacy technique and does not work as a general modern PHP bypass.

```text
/?language=/etc/passwd%00
```

- **Path truncation:** Some historical PHP versions had filename-length-related behavior that could truncate paths. Treat this as a legacy, version-dependent technique rather than a reliable modern bypass.

### Filter Bypasses

**Non-recursive traversal filtering**

If an application removes traversal sequences only once, nested or overlapping sequences may behave differently from the original input.

Examples to recognize during authorized testing:

```text
....//
..././
```

**Encoding differences**

Test whether URL decoding occurs before or after validation:

```text
%2e%2e%2f
```

Double encoding may also matter if the application or a proxy decodes input more than once.

**Approved path prefixes**

Example application behavior:

```php
include("languages/" . $_GET['language']);
```

Check whether validation applies to the final canonical path rather than merely checking whether the input begins with an approved directory name.

---

## 4. PHP Wrappers & Filters — Source Code Disclosure

### Reading PHP Source Without Executing It

PHP's `php://filter` wrapper can apply a filter to a resource before it is read.

Example:

```bash
curl 'http://example.com/?file=php://filter/convert.base64-encode/resource=index.php'
```

If the application returns Base64-encoded source, decode it locally:

```bash
echo '<BASE64_OUTPUT>' | base64 -d
```

### Wrapper Structure

| Component                  | Purpose                                    |
| -------------------------- | ------------------------------------------ |
| `php://`                   | Accesses PHP I/O streams                   |
| `php://filter/`            | Applies filters to a stream                |
| `convert.base64-encode`    | Encodes stream contents as Base64         |
| `resource=`                | Specifies the target resource              |
| `read=`                    | Specifies read filters in a filter chain   |

Example structure:

```text
php://filter/convert.base64-encode/resource=index.php
```

> [!warning]
> Wrapper availability and behavior depend on the PHP environment and how the application handles the supplied path. Only test in authorized labs/engagements and verify target scope.

---

## 5. Discovery & Fuzzing

### File and Directory Enumeration

Tools commonly used during authorized assessments:

- `ffuf` (see [[ffuf — Cheatsheet]])
- `gobuster`

Useful enumeration goals:

- Identify common application files and endpoints.
- Review HTTP status codes such as `200`, `301`, `302`, and `403`.
- Compare response lengths and content to identify potentially interesting results.
- Inspect discovered application source files when access is authorized.
- Identify configuration files, templates, include paths, and references to other resources.

### Wordlists

Common starting points include SecLists collections for:

- Directory and file discovery.
- PHP filename enumeration.
- LFI parameter and path testing.

Choose wordlists based on the target technology and the assessment's scope.

> [!tip]
> Undocumented parameters might be susceptible to file inclusion.

---

## 6. Escalation & Advanced Considerations

### Log File Inclusion / Log Poisoning

Concept:

1. Identify a file inclusion vulnerability.
2. Determine whether a log file is readable through the vulnerable inclusion path.
3. Assess whether attacker-controlled input is written into that log.
4. Determine whether the application interprets the included content as executable code.

**Impact:** Under suitable conditions, log inclusion can lead to remote code execution (RCE).

**Constraints:** The result depends on log-file permissions, application behavior, PHP configuration, and whether the included content is interpreted as PHP.

### Second-Order LFI

A second-order vulnerability occurs when user-controlled data is stored and later used in a file operation.

Example:

```php
$username = getUsernameFromDB($_GET['id']);
include($username);
```

The input may not be used as a path immediately. Instead, a database value derived from earlier input is later passed to `include()`.

Testing should trace the data flow from the original input to the eventual file operation.

### Other Areas to Investigate

- Path normalization and canonicalization.
- File upload and inclusion interactions.
- Application configuration and environment files.
- Template inclusion and template engine behavior.
- Differences between local file inclusion (LFI) and remote file inclusion (RFI).
- The permissions of the web server process.

---

## 7. Defense & Best Practices

- **Use allowlists:** Map user input to predefined template or language identifiers instead of accepting arbitrary paths.
- **Canonicalize paths:** Resolve the final filesystem path and verify that it remains inside the intended directory.
- **Restrict permissions:** Give the web server only the filesystem access it needs.
- **Disable unnecessary remote inclusion:** Keep PHP URL-inclusion settings disabled unless explicitly required.
- **Avoid displaying detailed errors:** Prevent filesystem paths and sensitive configuration details from leaking into production responses.
- **Validate at the point of use:** Account for data stored in databases, sessions, uploaded files, and logs.
- **Keep software updated:** Avoid relying on historical PHP behaviors as indicators of modern exploitability.
- **Use a WAF:** The universal way to harden applications is to utilize a Web Application Firewall (WAF), such as `ModSecurity`. When dealing with WAFs, the most important thing to avoid is false positives and blocking non-malicious requests.

---

## 8. Verification & Cleanup

- **Verification:** Confirm whether responses contain expected file contents, source code, or error differences that indicate inclusion behavior. Compare baseline and test responses (status code, length, and body).
- **Verification:** When testing wrappers/filters, confirm decoded output locally (for example, with `base64 -d`) before concluding source disclosure.
- **Cleanup:** Remove any temporary files created during testing (decoded source copies, downloaded logs, wordlist outputs) from your attack host.
- **Cleanup:** If you uploaded artifacts or poisoned logs during an authorized lab, revert or remove them per engagement/lab rules and stop any listeners/tunnels used for escalation.
