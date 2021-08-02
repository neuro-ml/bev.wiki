`bev` is specificaly designed to make it easy to access stored files from inside Python:

```python
from bev import Repository

# initialize the repo
#  here `version` is the git commit hash of the data you want to use
#  you can also use a git tag if you like
repo = Repository('path/to/your/repo', version='749335a')
# get the real path of `file.png`
image_path = repo.resolve('image.png')
# get the real path of `points.json` located inside of `annotations`
points_path = repo.resolve('annotations/points.json')
```
