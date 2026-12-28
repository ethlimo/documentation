---
description: Using Octopin to pin dWebsite content on IPFS
---

# Octopin

[Octopin](https://octopin.app/) is an IPFS pinning service with a web dashboard, an upload API for files and folders, and support for the standard [IPFS Pinning Service API](https://ipfs.github.io/pinning-services-api-spec/). A folder upload returns one root CID with the folder structure intact, which is what a dWebsite needs for its ENS content hash.

For a live example, [https://octopin.eth.limo](https://octopin.eth.limo) is a folder pinned on Octopin and set as the content hash of `octopin.eth`.

New to pinning? See [What is IPFS Pinning?](../ipfs/what-is-ipfs-pinning.md) for the concepts.

### Uploading via the Dashboard

1. Go to [octopin.app](https://octopin.app/) and sign up or log in.
2. Open **Upload** and switch to the **folder** tab.
3. Choose your site's build folder (for example `dist/` or `out/`), with `index.html` at its top level.
4. Select **pin folder to ipfs**. When the upload finishes, the page shows the root CID of the folder, which you can use as your ENS content hash.

### Uploading via the API

For scripts and CI, create an API key under **Settings** (keys start with `opk_`) and send the folder to the upload API. The `paths` field lists each file's path inside the folder, in the same order as the `file` parts, and has to come before the first file:

```bash
curl -X POST https://upload.octopin.app/api/upload \
  -H "Authorization: Bearer $OCTOPIN_KEY" \
  -F 'paths=["site/index.html","site/about.html","site/css/style.css"]' \
  -F "file=@site/index.html" \
  -F "file=@site/about.html" \
  -F "file=@site/css/style.css"
```

The shared top folder (`site/` above) is dropped, so `index.html` sits at the root of the CID. The response carries the CID and a gateway URL for the folder:

```json
{
  "ok": true,
  "data": {
    "cid": "bafybei...",
    "isDirectory": true,
    "urls": {
      "ipfs": "ipfs://bafybei.../",
      "path": "https://gateway.octopin.app/ipfs/bafybei.../"
    }
  }
}
```

{% hint style="info" %}
To limit phishing, the Octopin gateway serves HTML files from new free accounts as downloads instead of rendering them. This only affects previews on `gateway.octopin.app`. Your dWebsite renders normally through eth.limo and other IPFS gateways.
{% endhint %}

To build the request from every file in a build folder, and for resumable uploads of large folders, see the [Upload API documentation](https://octopin.app/docs/upload-api).

### Pinning an Existing CID

Content that is already on the IPFS network can be pinned by CID from the dashboard (**Upload**, **import** tab) or through the IPFS Pinning Service API, for example with Kubo:

```bash
ipfs pin remote service add octopin https://api.octopin.app/psa <your-api-key>
ipfs pin remote add --service=octopin --name=my-site <CID>
```

{% hint style="info" %}
Uploading files and folders works on every plan, including the free one. Pinning an existing CID needs a paid plan. See [octopin.app/pricing](https://octopin.app/pricing) for current limits.
{% endhint %}

### Using Your CID with ENS

Once your content is pinned, set the CID as the content hash of your ENS name (see [Updating Your ENS Content Records](../beginner/configuring-your-ens-name/updating-your-ens-content-records.md)) and your dWebsite is reachable at `https://yourname.eth.limo`.

### Best Practices

* Use relative paths in your HTML, CSS and JavaScript (for example `./css/style.css`), so the site works from any gateway or CID-based URL.
* Upload built assets only (`dist/`, `build/`, `out/`), not source code.

### Resources

* [Upload API documentation](https://octopin.app/docs/upload-api)
* [Pinning Service API documentation](https://octopin.app/docs/pinning-api)
