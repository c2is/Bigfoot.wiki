Bigfoot errors
==============

When throwing exception in Bigfoot, always use an error code using the following conventions:

- All error codes have five digits. The first two digit designates the bundle where the error occurs
- CoreBundle: starts with 00
- ContentBundle: starts with 01
- ContextBundle: starts with 02
- ImportBundle: starts with 03
- MediaBundle: starts with 04
- NavigationBundle: starts with 05
- SeoBundle: starts with 06
- UserBundle: starts with 07

Follows an exhaustive list of errors thrown in Bigfoot. This list must be kept up to date.

CoreBundle
----------

ContentBundle
-------------

ContextBundle
-------------

- 02001: Error with contextualized entities configuration (annotation or yml)