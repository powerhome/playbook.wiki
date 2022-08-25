### Using the Dry Run Feature (optional)

The release script supports "dry run" mode by simply adding `-- -d` to the end of the command listed above:
```
bin/rails pb_release:push -- -d
```

This feature also works for `pb_release:version` and is provided so that you may test the release script output before committing or publishing anything to the internet.

#### What Does it Do Differently?

- It does not create a release tag in Github
- It does not push gems to rubygems.org
- It does not publish NPM packages to npmjs.com
- It does not cleanup any resulting `.tar.gz` or `.gem` files

You can inspect and unpack the output and do whatever you need to with these when you use the `-- -d` "dry run" mode flag.