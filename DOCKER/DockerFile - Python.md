#DOCKER #PYTHON 

# DockerFile - Python

A basic **Dockerfile** for Python uses a base image of python (See Base Image Choice) in order to execute a python script or application based on Python. 

## Base image choice

|Base image|Use when|Trade-off|
|---|---|---|
|`python:3.12-slim`|Most web apps, APIs, and DevOps tools|Small, Debian-based, good compatibility|
|`python:3.12-alpine`|Very small images|May require extra build packages for compiled wheels|
|`python:3.12`|Maximum compatibility|Larger image|
|`python:3.12-bookworm`|Explicit OS/version control|Larger, predictable base|

Official Python images provide multiple variants, including standard, `slim`, and Alpine flavors; `slim` is usually the best default for a typical application image.