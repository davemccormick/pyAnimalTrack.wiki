Welcome to the pyAnimalTrack wiki!

API Documentation can be found here:
http://davemccormick.github.io/pyAnimalTrack/

To generate new Documentation, run the following commands:
pip install -U Sphinx

From the root of the checked out repo run:
sphinx-apidoc -f -o docs/ src/
cd into docs/
run make html

You should now have newly generated documentation in gh-pages/html/

Simply commit the newly generated files to the gh-pages branch in gh-pages/html and then run the push command: git push -u origin gh-pages

Your updated documentation should be available within 10m.
http://davemccormick.github.io/pyAnimalTrack/

Tutorial to setup found here:
http://raxcloud.blogspot.com.au/2013/02/documenting-python-code-using-sphinx.html