<h1 align="center">R Drive Image 7 - Disk Imaging and Backup Tool for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-8957e5?style=flat" alt="Version v1.0"></p>

<p align="center"><i>R Drive Image 7, partition backup, incremental snapshots, bootable recovery media, Windows imaging</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="R Drive Image 7 on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Open Install Guide</h2>

<p align="center">
  <a href="https://open-leaf.github.io/r-drive-image-7/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A backup engineer who has run R Drive Image 7 for about two years across a mixed fleet of desktops and a few physical servers, building full partition images before upgrades and incremental snapshots for the machines that change often.

## Opening question

> Q: What does R Drive Image 7 look like in your day to day?

The main screen, mostly. I point it at a disk, pick partitions, and write an image to an external drive or a network share. Most mornings that is one full image on a workstation and three or four incremental snapshots on laptops. The scheduler does the rest without me touching it.

## On the workflow

> Q: How do you start a new imaging job in R Drive Image 7?

I create a new task from the wizard, choose the disk or the individual partitions, then set the destination and the image name. I always enable compression and tick the option to verify the image after writing. That last tick costs time but has caught a bad external drive twice.

> Q: What does the middle of a session look like?
​
While the image writes I watch the progress pane and let it finish, no stopping midway. If I need to change what gets backed up later, I edit the existing task rather than making a new one. That keeps the schedule and the retention rules in one place.
​
> Q: How do you finish, export, or hand off an image job?

When a job completes I check the verify result in the log viewer, then copy the image to the offsite drive. Before a rebuild I mount the image from inside R Drive Image 7 and pull single files out. For bare metal I restore from bootable recovery media made on the same build.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Compression | best kept at defaults |
| Full images | overrated for day to day |
| Verify after write | worth the wait |
| Recovery media | test it before you need it |
| Retention rules | worth setting early |

## Closing question

> Q: What would you tell someone starting with R Drive Image 7 today?

Build the bootable recovery media on day one and boot from it once to prove it works. People skip that step and find out during an outage. After that, set retention on your incremental tasks so old snapshots clean themselves up instead of filling the target drive.

## Notes

R Drive Image 7 is a product of its publisher. Windows is a trademark of Microsoft Corporation. Features and behavior may differ between releases, so check the current product documentation for the version you have.

<!-- m:215e1f1cbb -->
