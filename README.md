# OMDLogs — Minecraft 1.21.4

This repository builds the OMDLogs plugin using Java 21 and Maven.

## Supported server software
The project targets Minecraft 1.21.4. The same plugin JAR is intended for Spigot, Paper, and Purpur 1.21.4, subject to successful build and runtime testing.

## Download
Open the **Actions** tab, select the latest successful **Build OMDLogs 1.21.4** run, and download the artifact named **OMDLogs-1.21.4**.

## Build
GitHub Actions decodes `OMDLogs-source.zip.b64`, extracts the Maven project, runs `mvn clean package`, and uploads `OMDLogs-1.21.4.jar`.

Do not commit Discord bot tokens or other secrets to this repository. Configure secrets only on the server.
