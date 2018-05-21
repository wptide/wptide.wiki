[[images/logo.png]]

## Vision

## Goals

## Overview
Tide services are responsible for the following:
* The Sync Server polls the WordPress.org API's for themes and plugins to process and writes them to a queue.
* The PHPCS Server reads messages from a queue and runs reports against both plugins and themes, then sends the results back to the Tide API.
* The Lighthouse Server reads messages from a queue and runs Google Lighthouse reports against the themes only, then sends the results back to the Tide API.