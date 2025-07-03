# Connecting to OpenShift Cluster Database

## Introduction
This document provides step-by-step instructions on establishing a connection to a SQL Server database hosted on an OpenShift cluster using SQL Server Management Studio (SSMS). One approach to achieving this connection is by utilizing the `oc` command-line tool to port-forward the database service, thereby enabling access to the database from your local machine.

## Prerequisites
* Access to the GKO Migration OpenShift cluster is required.

## Step 1: Installing and Configuring OpenShift Client CLI (`oc`)
Prior to connecting to the database, it is necessary to install and configure the OpenShift client CLI (`oc`) on your local machine. To do so, follow these steps:
* Download the `oc` client from the official OpenShift documentation.
* Adhere to the installation guidelines specific to your operating system.
* Upon successful installation, ensure that the `oc` client is added to your system's environment variables.

## Step 2: Logging into the OpenShift Cluster using `oc`
To log in to the OpenShift cluster using the `oc` command-line tool, follow these steps:
* Open a terminal or command prompt and run the following command: `oc login <cluster-url>`
* Enter your username and password when prompted to complete the login process
* Verify that you have successfully logged in by running `oc whoami`

## Step 3: Connecting to the Database
To connect to the database, perform the following steps:
* Utilize the `oc` command-line tool to port-forward the database service.
* Configure SSMS to establish a connection to the database using the port-forwarded connection.

## Step 4: Obtaining Database Credentials
To obtain the necessary database credentials, follow these steps:
* Retrieve the database username and password from the OpenShift cluster.
* If required, create a new database user or modify existing credentials accordingly.

