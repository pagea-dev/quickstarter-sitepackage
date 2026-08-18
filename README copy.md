Site Package for the project "Quickstarter Sitepackage"
=======================================================

Add some explanation here.

Content Blocks
--------------

This extension is a host extension for Content Blocks. New Content Blocks are
stored below `ContentBlocks/`:

    ContentBlocks/
    |__ ContentElements/<block-name>/config.yaml
    |__ PageTypes/
    |__ RecordTypes/
    |__ FileTypes/

Create them either in the backend module "Content Blocks" or via CLI:

    vendor/bin/typo3 make:content-block --extension=quickstarter_sitepackage

The `friendsoftypo3/content-blocks` entry in `composer.json` is what makes this
extension appear as a target in the Content Blocks GUI.
