## Outline

The idea is to have an automated test suite that helps us test OpenWayback, so that releases and refactoring can be carried out with more confidence.

It is not intended to be a full Java API test suite - that's what unit tests are for! The aim to to support deployment and system-integration level testing.

### Test areas

* Can load ARC/WARC/ARC.GZ/WARC.GZ created by H1, H3, wget 1.14  (c.f. that issue), warcprox, LAP, etc.
* Can cope with deduplicated WARCs, of various kinds:
    * URL-sensitive or URL-agnostic with or without headers in the de-dup record, so four combinations.
    * Plus WARC-Refers-To: pointing for filename variations?
    * TODO Add list of different WARC structures for doing this that are 'in the wild', not just the spec. ones.
* API tests:
    * XMLQuery API
    * CDX-server API
    * Memento API 