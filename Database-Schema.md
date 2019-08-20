![image of database schema](https://user-images.githubusercontent.com/9433472/63337318-aed09180-c338-11e9-987b-0608ba0d1490.png)

This image was generated with [our fork of ERAlchemy](https://github.com/wsi-cogs/eralchemy). To regenerate it, do something like this from the root of the `backend` repository:

```console
$ python3.7 -m venv venv
$ source venv/bin/activate
$ pip install -U pip setuptools
$ pip install -r requirements.base.txt
$ pip install git+https://github.com/wsi-cogs/eralchemy
$ ./generate-schema-diagram.sh schema.png
```

You will probably get slightly different results depending on your version of Graphviz; in particular, the rich formatting (bold, underlines) won't appear when using Graphviz installed via Homebrew on macOS.