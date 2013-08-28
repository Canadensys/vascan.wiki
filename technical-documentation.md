# Distribution images
Distribution images are dynamically generated according to the distribution data. We do not prerendered all possible images but we do keep the distribution image once generated for further requests. That means that http queries for images are handle by the web application and not served as static content by the container (Tomcat) or the web server (Apache). When a new version of the data is released, all distribution images are discarded.
Distribution images are generated as SVG files and a PNG version is automatically produced using [Apache Batik](http://xmlgraphics.apache.org/batik/).

# Taxonomy
## Synonyms
## Hybrid parents

# Lookup table
## Denormalization
## Nested sets
## computed status

