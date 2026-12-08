# Manila RoadSafe & Dispatch — Public Test Downloads

Use the web app or download the Windows installer to try Manila RoadSafe & Dispatch. This repository contains the installer release, this guide, and a synthetic sample CSV. It does not contain the full application source code or real EMR records.

## Open the web app

Visit [Manila RoadSafe & Dispatch](https://ojt-capstone.vercel.app/). The web app opens with demo data, so you can explore it without downloading a file.

## Download the Windows app

Download the [Windows installer](https://github.com/WBDillague/Manila-RoadSafe-Downloads/releases/latest/download/Manila%20RoadSafe%20%26%20Dispatch%20Setup%201.0.0.exe), open it, and follow the installer steps. You do not need Node.js or Visual Studio Code to install it.

The installer is not code-signed. Windows may show a security warning because it cannot confirm the publisher. Only install it if you trust the source; do not bypass a warning that says the file is unsafe.

## Try the sample CSV

Download [`Manila_RoadSafe_Synthetic_EMR_Sample.csv`](sample-data/Manila_RoadSafe_Synthetic_EMR_Sample.csv), open the web app, choose **Upload CSV**, and select the downloaded file.

This sample is computer-generated for testing. It is not the Manila DRRMO-GIS Hub's real EMR data and should not be used to make real emergency-response decisions. Do not upload private or sensitive incident records to a shared computer.

## What the app does

The app maps incident records within Manila barangay boundaries, summarizes crash patterns, and lets you explore a simplified ambulance-staging simulation. The simulation does not use road networks, traffic, real response times, or actual ambulance locations. It is for academic demonstration only.

The app processes an uploaded CSV in your browser and does not send that CSV to the app server. An internet connection is needed to load the web app and map background.
