# CONTENTS OF THIS FILE
   
 * Introduction
 * Module Requirements
 * Installation
 * Configuration
 * Troubleshooting
 * Maintainers


## Introduction
Integrates the contrib Group module with the 3.4.0 (Drupal >= 11) Book module.

One book can belong to many groups. Without this integration module one would 
need to manually add each book page to each group, and (re)move each book 
page when a book is removed from a group and/or moved to another group.

With this module, once a book belongs to a group: 

* each (new) child page will automatically belong to the same group
* when a book is removed from a group, each child page will be removed as well
* (TODO) when a book moves to another group, its child pages will move as well

## Module Requirements
* Book 3.4.0
* Group (contrib)
* Group Node (contrib, part of Group) 

## Installation
Enable module.

## Configuration
There is nothing to configure

## Troubleshooting
An admin interface is available at {path} to enable display and/or 
logging of debug information.

## Maintainers
Original creator:
 * Joeri Poesen (jpoesen) - https://drupal.org/u/jpoesen
Drupal 11 / 3.x support:
 * https://drupal.org/u/gdttn https://github.com/gdttn
