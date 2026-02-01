# PWA Kit Generated App

Welcome to the PWA Kit!

In this exercise, you’re going to take the Custom API call [built previously](https://github.com/tadeu-dutra/pwakit-mrt-project) and turn it into a more appealing
component that we can add to the Account page: http://localhost:3000/account

# PWA Kit B2C Custom Loyalty Component

A Salesforce PWA Kit storefront extension featuring a custom Account Loyalty component integrated with a custom API.

## Overview
-   Node 18 or later
This project extends the PWA Kit Retail React App with custom components and pages:

- **Account Loyalty Component** - Displays customer loyalty details by calling a custom API endpoint
- **Enhanced Account Profile** - Extended profile page with integrated loyalty information
- **Custom Home Page** - Customized home page with hero, product sections, and Einstein recommendations
- **New Custom Route** - Example custom route page implementation

### Run the Project Locally

```bash
npm start
-   Node 18+
-   npm 9+

### Installation

```bash
npm install
```
This will open a browser and your storefront will be running on http://localhost:3000

### Deploy to Managed Runtime

```
npm run push -- -m "Message to help you recognize this bundle"
```

**Note**: This command will push to the MRT project that matches the name field in `package.json`. To push to a different project, include the `-s` argument.
### Available Pages

-   **Home** - http://localhost:3000/
-   **Account Profile** - http://localhost:3000/account
-   **Custom Route** - http://localhost:3000/my-new-route


**Important**: Access to the [Runtime Admin](https://runtime.commercecloud.com/) application is required to deploy bundles. To learn more, read our guide to [Push and Deploy Bundles](https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/pushing-and-deploying-bundles.html).

## Customizing the application

This version of the application uses [Template Extensibility](https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/template-extensibility.html) to empower you to more easily customize base templates. Please refer to our documentation for more information.
**Note**: Pushes to the MRT project matching the name in `package.json`. Use `-s` to push to a different project.
## 🌍 Localization

See the [Localization README.md](./packages/template-retail-react-app/translations/README.md) for important setup instructions for localization.
## Project Structure

### Custom Components

- **Account Loyalty Component** (`overrides/app/components/account-loyalty/`)
	- Fetches customer loyalty data from a custom API endpoint
	- Displays loyalty information on the Account page
	- Integrates with Commerce SDK for authentication

### Custom Pages

- **Account Profile** (`overrides/app/pages/account/`)
	- Extended account profile page with loyalty component integration

- **Home Page** (`overrides/app/pages/home/`)
	- Customized home page with hero section, product scrollers, and Einstein recommendations

- **My New Route** (`overrides/app/pages/my-new-route/`)
	- Example custom route implementation


## 📖 Documentation

The full documentation for PWA Kit and Managed Runtime is hosted on the [Salesforce Developers](https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/overview) portal.

## Further documentation
See the [Localization README.md](./translations/README.md) for important setup instructions for localization.
For more information on working with the PWA Kit, refer to:

-   [Get Started](https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/getting-started.html)
-   [Skills for Success](https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/skills-for-success.html)
-   [Set Up API Access](https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/setting-up-api-access.html)
-   [Configuration Options](https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/configuration-options.html)
-   [Proxy Requests](https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/proxying-requests.html)
-   [Push and Deploy Bundles](https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/pushing-and-deploying-bundles.html)
-   [The Retail React App](https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/retail-react-app.html)
- [Template Extensibility](https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/template-extensibility.html)
- [Configuration Options](https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/configuration-options.html)
- [Proxy Requests](https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/proxying-requests.html)
- [Push and Deploy Bundles](https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/pushing-and-deploying-bundles.html)
