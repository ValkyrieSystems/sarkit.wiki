# Create a release
1. Tag the desired release commit with an annotated `vX.Y.Z` tag and push to GitHub. This is done from the command line, e.g.
   ```console
   $ git tag -a vX.Y.Z -m "vX.Y.Z"
   $ git push origin tag vX.Y.Z
   ```

1. In GitHub, run the ["Publish to PyPI"](https://github.com/ValkyrieSystems/sarkit/actions/workflows/pypi.yml) workflow **from the `vX.Y.Z` tag you just made**.

1. Reviewer: review the deployment request, at a minimum verifying that the tag is appropriate and on the desired commit.