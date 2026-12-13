# SurfacePHP Terminal

Native terminal emulator view. Install `surfacephp/terminal` from a private Composer repository
and rebuild your native app. The package selects the NSH `terminal`
feature through Composer metadata. It requires a feature-aware SurfacePHP SDK.

```php
use Surface\Terminal\Terminal;

Terminal::view('console');
```

Write output with Terminal::write after mounting. Connect onData to your own input handler. This view does not spawn a shell.

Use the returned node in your SurfacePHP component tree.
