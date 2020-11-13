### Starting quokka

The quokka server, which provides most of the quokka functionality, runs as a flask application, and is built following the tutorial examples that exist in the flask documentation. As such, quokka starts when flask is run in the quokka directory with the `flask run` command.

You can see this in the `run-all.sh` and `run-quokka.sh` scripts.

### Quokka entry point

When flask is run as above, it will look at the file __init__.py - this is a flask-specific thing. But that means, if you want to look at how quokka works, the place to look is at the main __init__.py file.

> _Note that Python makes liberal use of "__init__", so there will be other files by this name. We are talking about the main __init__.py file, which is located at_ `quokka/quokka/__init__.py`