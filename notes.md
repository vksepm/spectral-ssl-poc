- Use the `http.systemCertificates` setting to control loading CA certificates from the OS.
- Use the `http.experimental.systemCertificatesV2` setting for experimental OS certificate loading.

The http.systemCertificates setting controls whether CA (Certificate Authority) certificates should be loaded from the operating system. On Windows and macOS, if you turn this setting off, you need to reload the VS Code window for the change to take effect. This setting is useful if you want VS Code to trust the same certificates as your OS, which is important for environments with custom or enterprise CAs.

The http.experimental.systemCertificatesV2 setting enables experimental loading of CA certificates from the OS using a more general approach than the default implementation. This is an advanced/experimental feature and may improve compatibility with some certificate stores or environments.



When http.systemCertificates is set to false, Visual Studio Code does not load CA certificates from the operating system. Instead, it relies on the default Node.js certificate store, which includes only the built-in certificates bundled with Node.js. This means custom or enterprise CA certificates installed on your OS will not be trusted by VS Code.

When http.systemCertificates is set to true, Visual Studio Code loads CA certificates from the operating system's certificate store. On Windows, this means certificates trusted by Windows; on macOS, those trusted by the Keychain. This allows VS Code to trust custom or enterprise CA certificates installed on your OS.

https://stackoverflow.com/questions/36506539/how-do-i-get-visual-studio-code-to-trust-our-self-signed-proxy-certificate



https://github.com/stoplightio/vscode-spectral/issues/131#issuecomment-2543187287

On 1.1.4 with Windows 11 it works (not tested older versions) by setting something like this (make sure to restart vscode after setting):

```
[Environment]::SetEnvironmentVariable('NODE_EXTRA_CA_CERTS', 'C:\yourcorp-cert.crt', 'User')
```

In PowerShell constrained mode, this will do:

```
setx NODE_EXTRA_CA_CERTS "C:\yourcorp-cert.crt'"
```