To provide a better user experience for installing pdt related products, we will provide a central repository which mirrors all available extensions.

## Provide mirrors using tycho

The current plan is to provide a github repository with a maven/tycho project that will build a p2 repository containing mirrored artifacts of various projects.

A current example can be found here:  https://github.com/pulse00/p2-mirror

### Running the example:

* git clone https://github.com/pulse00/p2-mirror
* mvn clean install
* mvn site

`mvn site` will publish the generated p2 repository to the `gh-pages` branch of that repository using the [github maven plugins](https://github.com/github/maven-plugins)

## Repository structure

The categorization of the repo in the current state is quite chaotic, as all vendors have their own categories:

http://twitpic.com/a6hqnr/full

I'd suggest we try to refactor the categories in a more meaningful manner:

- PEP Core Extensions
   - PEP Core
   - PEP Indexing
- Libraries
   - PEAR Library
   - Doctrine ORM
- Toolchains
   - PHPMaven Feature
   - Composer
   - Phing
- Tools
   - PHPUnit
   - CodeSniffer
   - PHP Copy/Paste Detection
   - PHP Depend
   - PHP Mess Detector
- Text Editors
   - Smarty Editor
   - Twig Editor
   - Json Editor
- Frameworks / Content Content Management
   - Symfony2
   - Yii
   - Drupal
- Ecommerce
   - Magento Plugin