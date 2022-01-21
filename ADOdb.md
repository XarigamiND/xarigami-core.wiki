# ADOdb integration

[ADOdb](https://adodb.org/dokuwiki/doku.php) is the database library in XarigamiND.

## Notes about old Xarigami patch

Original Xarigami 1.5.5 had an older ADOdb version with some minor patches applied. These patches has been removed, but can be examined with this diff if needed ([commit](https://github.com/XarigamiND/xarigami-core/commit/f1484a707c375e8eb375cb2cbbfe9031b33df907)). They included

* replacement to obsolete mysql_list_dbs in MySQL
* auto-select database in MetaColumns() in MySQLi
* set bytea_output='escape' in _connect() in PostgresSQL
* handle comma separated fields list in MetaIndexes() in Sqlite

```
git diff --ignore-space-at-eol 672afe8a271092d2d59fc7db3ca9476a8cc93824 f1484a707c375e8eb375cb2cbbfe9031b33df907
```
