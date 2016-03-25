Welcome to the pyAnimalTrack wiki!

API Documentation can be found here:


To generate new Documentation, run the following commands:
Check out the gh-pages branch of this repo
From the root of the checked out repo run:
sphinx-apidoc -f -o docs/ src/
cd into docs/
run make html

You should now have newly generated documentation in gh-pages/html/

Simply commit the newly generated files in gh-pages/html and then run the push command: git push -u origin gh-pages

Your updated documentation should be available within 10m.

