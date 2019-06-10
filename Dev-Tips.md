cd into the client folder and run `npm link` to create a symlink of this package in the global node_modules folder. This will allow you to run the CLI with the `nim` command

Running `npm link` will "modify" the index.js file by adding the permissions for the current user. If you encounter a "permission denied" error when running `nim` just re-rum `npm link`