# Contributing to e-Shelf
So you want to contribute code to e-Shelf? Awesome!
We encourage the following for getting enhancements/fixed incorporated into e-Shelf.

1. Browse the source
2. Report bugs on GitHub Issues
3. Fork the repo and submit a pull request on GitHub, bonus points for increasing the testing coverage

## Testing 
<!-- [We](https://coveralls.io/r/NYULibraries/getit?branch=master)
[love](https://coveralls.io/r/NYULibraries/exlibris-nyu?branch=master)
[tests](https://coveralls.io/r/scotdalton/exlibris-aleph).
[Seriously](https://coveralls.io/r/scotdalton/exlibris-primo). -->
We love tests.
Please make sure you have tests to accompany your code changes.
A pull request with just a failing test is lovely.  
A pull request with just code changes and no tests is whatever the opposite of lovely is.
Tests are in [`test`](/NYULibraries/eshelf/blob/master/test).
For testing framework, we use the [default Rails mechanisms](http://guides.rubyonrails.org/testing.html).
For deterministic HTTP testing we use [VCR](/vcr/vcr).

## Environments
Check out the various [environments](wiki/Environments) available.

## Jenkins
We use Jenkins and capistrano to deploy our code, so once your pull request has been merged, the changes will be
pushed automatically to the appropriate environment.

## Components
There are many different parts to e-Shelf, which means plenty of opportunities to contribute to improving the application.
The main components are detailed below.

### UI
This being a rails application, UI components are in [`app/views`](/NYULibraries/eshelf/blob/master/app/views) 
and [`app/assets`](/NYULibraries/eshelf/blob/master/app/assets).  At the NYU Division of Libraries we have a 
[shared set of layouts and assets](/NYULibraries/nyulibraries_assets) that we leverage across applications so 
you may want to start there.

Keep in mind we use [Twitter's Bootstrap](http://twitter.github.io/bootstrap/) front-end framework to, well, bootstrap
our UI.

### Records and External Systems

### Send/Share Options

### Login
We use a custom extension of [Authlogic](/binarylogic/authlogic) for [PDS](/scotdalton/authpds) at [NYU](/scotdalton/authpds-nyu).
