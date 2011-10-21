Welcome to the Viking wiki!

All my github code should be considered 'Works In Progress' available for use and feedback ; but are liable to be rebased at any time to address issues in commits of that branch.

Thus I don't recommend creating any derivative works based on these branches (other than the master branch) -
it's better to base work from SF master.


Note I've created an experimental branch for Geotagging Images.
ATM I've decided to make it *on* by default and thus creates a new dependency on libexif

* For building this means package 'libexif-dev' or similar needs installing on the system.

However it can be disabled via the configure '--disable-geotag' option.