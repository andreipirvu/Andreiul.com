# Lab 3 front door as an image: nginx terminates TLS in front of OpenSearch Dashboards.
# Pinned by tag and digest, so the build never floats; Dependabot proposes updates and
# the scan job fails on HIGH or CRITICAL (1.27-alpine had 70). compose.yaml must run the
# same digest: tests/test_pinning.py fails when the two differ.
FROM nginx:1.31.10-alpine-slim@sha256:c293b28729906d97fa5302fce3bd79bd27a3ea9a5d9604e21c6ff0ebf14549fc

# Site config only. Certificates stay out of the image and are mounted at runtime
# from certs/ (git-ignored), exactly as in compose.yaml.
COPY frontdoor.conf /etc/nginx/conf.d/default.conf

EXPOSE 443
