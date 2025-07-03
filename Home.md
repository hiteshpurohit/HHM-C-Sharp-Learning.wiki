# Connecting to OpenShift Cluster Database

## Introduction
This document provides step-by-step instructions for establishing a connection to a SQL Server database hosted on an OpenShift cluster using SQL Server Management Studio (SSMS). One approach to achieving this connection involves utilizing the `oc` command-line tool to port-forward the database service, thereby enabling access to the database from your local machine.

## Prerequisites
* Access to the GKO Migration OpenShift cluster is required.

## Step 1: Installing and Configuring OpenShift Client CLI (`oc`)
Before connecting to the database, you must install and configure the OpenShift client CLI (`oc`) on your local machine. To do so, follow these steps:

* Download the `oc` client from the official OpenShift documentation.
* Follow the installation guidelines specific to your operating system.
* After successful installation, ensure that the `oc` client is added to your system's environment variables.

## Step 2: Logging into the OpenShift Cluster using `oc`
To log in to the OpenShift cluster using the `oc` command-line tool, follow these steps:

* Log in to the GKO cluster console.
* In the top-right corner, click on your account icon and select "Copy login command".
* A new tab will open displaying the `oc` login command.
* Copy the command, excluding the port number, and execute it in your command prompt.
* Upon executing the command, you will be authenticated to your GKO cluster via the CLI.
* Select the project using the following command: `oc project <project-name>`

## Step 3: Connecting to the Database
To establish a connection to the database, perform the following steps:

* Use the `oc` command-line tool to port-forward the database service.
* Configure SSMS to connect to the database using the port-forwarded connection.

## Step 4: Obtaining Database Credentials
To obtain the necessary database credentials, follow these steps:

* Retrieve the database username and password from the OpenShift cluster.
* If necessary, create a new database user or modify existing credentials accordingly.
