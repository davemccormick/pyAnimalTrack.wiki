Welcome to the pyAnimalTrack wiki!

API Documentation can be found here:
http://davemccormick.github.io/pyAnimalTrack/

To generate new Documentation, run the following commands:
pip install -U Sphinx

This requires 2 branches with an individual check out each, the master where the actual source code lives, and a gh-pages branch which has the documentation.
The folder structure should look like:

`Project`

`|-pyAnimalTrack <master`

`|-pyAnimalTrackDocs/html <gh-pages`


From the root of the checked out master repo run:
sphinx-apidoc -f -o docs/ src/pyAnimalTrack/
cd into docs/
run make html

You should now have newly generated documentation in ../../pyAnimalTrackDocs/html

add/commit all files, then push to the gh-pages branch.
git push origin gh-pages

Your updated documentation should be available.
http://davemccormick.github.io/pyAnimalTrack/

Tutorial to setup found here:
http://raxcloud.blogspot.com.au/2013/02/documenting-python-code-using-sphinx.html