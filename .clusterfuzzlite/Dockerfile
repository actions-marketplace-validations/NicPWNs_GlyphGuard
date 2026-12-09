# ClusterFuzzLite build image for GlyphGuard's Atheris fuzz targets (see tests/fuzz/).
FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:135280f34fd139600eba70c005ac077991e70fee6e10f2dd546949c8ec1ef4aa
COPY . $SRC/glyphguard
WORKDIR $SRC/glyphguard
COPY .clusterfuzzlite/build.sh $SRC/
