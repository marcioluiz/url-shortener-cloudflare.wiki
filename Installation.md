# Pre-requisites

- A domain for your short URLs, e.g. `example.com`
- A Cloudflare account

# Installation

Follow these steps to setup your own, super-fast URL shortener in minutes.

## 1. Fork the Repository

[Fork this repository](https://github.com/marcioluiz/url-shortener-cloudflare/fork) to your GitHub account.

## 2. Setup the Cloudflare Page

1. Log into the [Cloudflare Dashboard](https://dash.cloudflare.com/)
1. Click **Workers & Pages**
1. Click **Create Application**
1. Click the **Pages** tab
1. Click **Connect to Git**
1. Select your repository and click **Begin Setup**
1. Leave the defaults for everything, except:
   1. **Build command**: `npm run build`
   1. **Build output directory**: `dist`
1. Click **Environment variables (advanced)** and add the [variables you want](#environment-variables) (`DOMAIN` at a minimum)
1. Click **Save and Deploy**

## 3. Setup the KV Store

TBA

## 4. Setup the D1 Database

TBA

## 5. Setup Access

TBA

# Environment Variables

Configuration is performed through Cloudflare Pages' Environment variables.

| Environment Variable | Required | Default | Description                                                                           |
| -------------------- | -------- | ------- | ------------------------------------------------------------------------------------- |
| `DOMAIN`             | **YES**  |         | The domain for your URL shortener. This will be used as the base for your short URLs. |
| `SHORT_CODE_LENGTH`  | No       | 4       | The length to use for automatically generated short-codes.                            |
| `LINK_TO_DASH`       | No       | false   | Set to true to show a link to your dashboard on the public home page.                 |
