File share permissions and ACLs sometimes cause git to believe that file modes have changed when they haven't.

Here's how to ignore that:

```sh
git config core.fileMode false
```