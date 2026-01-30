Follow this guide to set up your Jupyter notebook environment for this class.
1. Go to the [GCP console](https://console.cloud.google.com/).
1. Type "Vertex AI" in the GCP search bar and go to the Vertex AI page (or scroll down to find it on the left navigation panel).
1. Click on Workbench from the left-hand menu  (scroll down to find it under the Notebooks heading).
1. You should see an Enable Notebooks API link at the top of the page. Click on it to enable this API.
1. Once the API is enabled, make sure the "View:" line has the Instances tab highlighted.
1. Click on the "+ Create New" button near the top of the page.
1. On the New instance panel, enter a name for your notebook VM (e.g. notebook1).
1. For the region, choose us-central1 (Iowa) and for the zone, accept the default value.
1. Keep the defaults for network (default) and subnetwork.
1. Click on Advanced options.
1. On Details, click Continue (at the bottom).
1. On Environment, click Continue.
1. On Machine type, select "N1" on the table, and keep the default type (n1-standard-2).
1. On Idle shutdown, change the Time to 10 minutes. Click Continue.
1. Do not change any other settings.
1. Click Continue (at the bottom) on any section not checked with blue, until reaching the last section.
1. Click the Create button at the bottom of the page to create your instance.
1. Once your instance comes up (is checked), click on the Open JupyterLab link to open it.
1. Enable the suggested APIs (new pages will open for each API).
1. Your Jupyter Lab setup is complete, you can go back to the MySQL guide to finish the setup.