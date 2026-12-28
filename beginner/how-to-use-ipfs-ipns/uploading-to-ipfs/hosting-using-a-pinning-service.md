# Hosting using a pinning service

#### Pinning services <a href="#pinning-services" id="pinning-services"></a>

An easy way to make sure important data is retained is to use a pinning service. These services run lots of IPFS nodes and will _pin_ your data for you! This way, you don't have to run and maintain your own IPFS node. See [What is IPFS Pinning?](../../../ipfs/what-is-ipfs-pinning.md) for why pinning is necessary, and the [Persistence page](https://docs.ipfs.tech/concepts/persistence/) for more information on pinning services.

**4Everland** <a href="#4everland" id="4everland"></a>

1. Go to [dashboard.4everland.org](https://dashboard.4everland.org) and sign up or log in.
2. Follow the [instructions](https://docs.4everland.org/hositng/guides/creating-a-deployment) to create a new deployment.
3. Setup your site [configuration](https://docs.4everland.org/hositng/guides/site-deployment).

**PinMe** <a href="#pinme" id="pinme"></a>

1. Install the CLI: `npm install -g pinme`
2. Authenticate with `pinme login`.
3. Upload your site: `pinme upload ./dist` — the CLI returns the IPFS CID of your content.

See our [PinMe guide](../../../ipfs-pinning-providers/pinme.md) for details.

**Pinata** <a href="#pinata" id="pinata"></a>

1. Go to [Pinata.cloud (opens new window)](https://pinata.cloud/)and sign up or log in.
2. Select **Upload** and click **Browse**.
3. Navigate to your `index.html` file and click **Open**.
4. Click **Upload**.
5.  You should be able to see your `index.html` file pinned:

    ![The Pinata Pin Explorer screen showing the index.html pinned.](../../../.gitbook/assets/pinning-service-01.png)
6.  Click your `index.html` file to open your website through the Pinata gateway.

    ![Random planet fact website pinned using Pinata and displayed in Firefox](../../../.gitbook/assets/pinning-service-02.png)

See our [Pinata guide](../../../ipfs-pinning-providers/pinata.md) for details, including SDK/API uploads and pinning existing CIDs.

**Octopin** <a href="#octopin" id="octopin"></a>

1. Go to [octopin.app](https://octopin.app/) and sign up or log in.
2. Open **Upload**, switch to the **folder** tab and choose your site folder.
3. Select **pin folder to ipfs**. The page shows the root CID when the upload finishes.

See our [Octopin guide](../../../ipfs-pinning-providers/octopin.md) for details, including API uploads and pinning existing CIDs.

### &#x20;<a href="#set-up-a-domain" id="set-up-a-domain"></a>
