# PHPMailer integration

[PHPMailer](https://github.com/PHPMailer/PHPMailer/) is integrated in the _mail_ module in core system.

## Old versions

**These changes are not reproduced in PHPMailer 6.x upgrade**

Xarigami changes from original release can be viewed with this ([commit](https://github.com/XarigamiND/xarigami-core/commit/3664e89b595452fa10b26243b76ab102f0854ffd)). They do:

* check for availability of function ini_set() at two places
* add a Received header with the visitor's IP address


```
git diff 1200818997ec9f5aee92939aa4b21b5ae1ae3f19 3664e89b595452fa10b26243b76ab102f0854ffd
```