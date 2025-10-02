![Code Snippets Banner](https://github.com/ServiceNowDevProgram/code-snippets/assets/31702109/f9fa072a-4c0c-426b-8eed-200c6616ff60)

Welcome to ServiceNow's Code Snippets community repository, managed by the Developer Program and the sndevs Slack community.

Inside this repository, you will find community submitted code-snippets and their variants for different use-cases.

> Interested in our other ServiceNow Hacktoberfest projects? See the main repository [here](https://github.com/ServiceNowDevProgram/Hacktoberfest) or see our official blog post [here](https://devlink.sn/hacktoberfest).

**Note:** ServiceNowDevProgram has many repositories that can be imported directly into ServiceNow, this is not one of them; This repository is meant to be edited directly in GitHub or any other Git-enabled IDE like VS Code.

## Disclaimer

Please note the following:

1. **Community-Sourced Code**: The code found in this repository is contributed by members of the community and has not been vetted or officially endorsed by the repository owners.

2. **Use at Your Own Risk**: Users are advised to exercise caution and thoroughly review the code before implementing it in their ServiceNow instances. We strongly recommend a comprehensive review to ensure the code aligns with your specific requirements and security standards.

3. **Reporting Mistakes and Issues**: If you come across any mistakes, issues, or improvements in the code, we encourage you to report them and consider contributing to the repository by submitting corrections or enhancements.

4. **No Warranty or Support**: This repository is provided as-is, without any warranties or guarantees. It does not come with official support from the ServiceNow team or the repository owners.

By using the code from this repository, you acknowledge that you have read and understood this disclaimer. Your use of the code is at your own discretion and risk.

We appreciate your participation and contributions to this community-driven project. Let's collaborate to make it a valuable resource for ServiceNow developers and enthusiasts.

🔔🔔🔔<br>
**_CONTRIBUTORS must follow all guidelines in [CONTRIBUTING.md](CONTRIBUTING.md)_** or run the risk of having your Pull Requests labeled as spam.<br>
🔔🔔🔔

## Table of Contents

- [How to Use This Repository](#how-to-use-this-repository)
- [Repository Organization](#repository-organization)
- [Folder Structure and Naming Conventions](#folder-structure-and-naming-conventions)
- [Quick Reference: Find Snippets by Topic](#quick-reference-find-snippets-by-topic)
- [Contributing](#we-invite-you-to-contribute)
- [Leaderboard](#leaderboard)

## How to Use This Repository

### Finding the Right Snippet

1. **Browse by Category**: Navigate through the [6 major categories](#repository-organization) below to find snippets organized by their functional area.

2. **Search by Topic**: Use the [Quick Reference](#quick-reference-find-snippets-by-topic) section to find snippets by common ServiceNow topics and keywords.

3. **Use GitHub Search**: Press `/` on GitHub and search for keywords like "GlideRecord", "REST API", "Client Script", etc.

### Using Snippets in Your ServiceNow Instance

1. **Navigate to the Snippet**: Click through the folder structure to find the snippet you need.

2. **Review the Code**: Each snippet typically includes:
   - A descriptive folder/file name
   - Code implementation
   - Comments explaining functionality
   - Usage context or prerequisites (when available)

3. **Copy and Adapt**: 
   - Copy the code from the snippet file
   - Navigate to the appropriate location in your ServiceNow instance (e.g., Business Rules, Client Scripts, etc.)
   - Paste and modify the code to fit your specific requirements
   - **Always test in a sub-production instance first!**

4. **Understand the Context**: Pay attention to:
   - Which ServiceNow component the snippet is meant for (e.g., Business Rule, Script Include)
   - Any dependencies or prerequisites mentioned
   - The ServiceNow version compatibility (if noted)

### Best Practices

- **Review Before Using**: Always review and understand code before implementing it in your instance
- **Test Thoroughly**: Test snippets in a development/test instance before production deployment
- **Customize as Needed**: Adapt snippets to match your specific use case and coding standards
- **Check for Updates**: Snippets may be updated by the community; revisit for improvements

## Repository Organization

The repository is organized into **6 major categories** that cover all aspects of ServiceNow development:

### 📚 [Core ServiceNow APIs](Core%20ServiceNow%20APIs/)
Essential ServiceNow JavaScript APIs and classes including GlideRecord, GlideAjax, GlideSystem, GlideDate, GlideDateTime, and other foundational APIs.

### ⚙️ [Server-Side Components](Server-Side%20Components/)
Server-side code including Background Scripts, Business Rules, Script Includes, Scheduled Jobs, Transform Map Scripts, and other server-executed components.

### 🖥️ [Client-Side Components](Client-Side%20Components/)
Client-side code including Client Scripts, Catalog Client Scripts, UI Actions, UI Scripts, UI Pages, and UX framework components.

### 🚀 [Modern Development](Modern%20Development/)
Modern ServiceNow development approaches including Service Portal, NOW Experience Framework, GraphQL implementations, and ECMAScript 2021 features.

### 🔗 [Integration](Integration/)
External system integrations, data import/export utilities, RESTMessageV2 examples, Mail Scripts, MIDServer utilities, and attachment handling.

### 🎯 [Specialized Areas](Specialized%20Areas/)
Domain-specific functionality including CMDB utilities, ITOM scripts, Performance Analytics, ATF Steps, Agile Development tools, and other specialized use cases.

## Folder Structure and Naming Conventions

### Organization Principles

This repository follows a hierarchical structure designed for intuitive navigation:

```
Category/
├── API or Component Type/
│   ├── Specific Use Case or Feature/
│   │   ├── snippet-file.js
│   │   └── README.md (optional)
```

### Naming Conventions

- **Folders**: Use descriptive names with spaces (e.g., `Catalog Client Script`, `Business Rules`)
- **Subfolders**: Describe the specific functionality (e.g., `Calculate age on based on date of birth`, `Email Notification on Insert`)
- **Files**: Typically named `README.md` for documentation or descriptive `.js` files for code
- **Consistency**: Similar patterns are grouped together for easier discovery

### Category Breakdown

Each major category contains subfolders for specific ServiceNow components:

**Core ServiceNow APIs**: GlideRecord, GlideAjax, GlideSystem, GlideDate, GlideDateTime, GlideElement, GlideFilter, etc.

**Server-Side Components**: Background Scripts, Business Rules, Script Includes, Scheduled Jobs, Transform Map Scripts, etc.

**Client-Side Components**: Client Scripts, Catalog Client Scripts, UI Actions, UI Scripts, UI Pages, UI Macros, UX components, etc.

**Modern Development**: Service Portal, Service Portal Widgets, NOW Experience, GraphQL, ECMAScript 2021, etc.

**Integration**: REST APIs, SOAP, Import Sets, Mail Scripts, MIDServer, Attachment handling, Azure AD, etc.

**Specialized Areas**: CMDB, ITOM, Performance Analytics, ATF, Agile, Flow Actions, Formula Builder, Notifications, etc.

## Quick Reference: Find Snippets by Topic

Use this guide to quickly locate snippets by common ServiceNow topics and keywords:

### 📊 Data Operations
- **GlideRecord**: [Core ServiceNow APIs/GlideRecord](Core%20ServiceNow%20APIs/GlideRecord)
- **GlideQuery**: [Core ServiceNow APIs/GlideQuery](Core%20ServiceNow%20APIs/GlideQuery)
- **GlideAggregate**: [Core ServiceNow APIs/GlideAggregate](Core%20ServiceNow%20APIs/GlideAggregate)
- **Import Sets**: [Integration/Import Sets](Integration/Import%20Sets)
- **Transform Maps**: [Server-Side Components/Transform Map Scripts](Server-Side%20Components/Transform%20Map%20Scripts)

### 🌐 Integration & APIs
- **REST API**: [Integration/RESTMessageV2](Integration/RESTMessageV2), [Integration/Scripted REST Api](Integration/Scripted%20REST%20Api)
- **SOAP**: [Integration/Scripted SOAP Incident Creation](Integration/Scripted%20SOAP%20Incident%20Creation)
- **GraphQL**: [Modern Development/GraphQL](Modern%20Development/GraphQL)
- **GlideAjax**: [Core ServiceNow APIs/GlideAjax](Core%20ServiceNow%20APIs/GlideAjax)
- **HTTP Requests**: [Core ServiceNow APIs/GlideHTTPRequest](Core%20ServiceNow%20APIs/GlideHTTPRequest)
- **Attachments**: [Integration/Attachments](Integration/Attachments)
- **Azure AD**: [Integration/AzureAD Integration](Integration/AzureAD%20Integration)

### 🖥️ User Interface
- **Client Scripts**: [Client-Side Components/Client Scripts](Client-Side%20Components/Client%20Scripts)
- **Catalog Client Scripts**: [Client-Side Components/Catalog Client Script](Client-Side%20Components/Catalog%20Client%20Script)
- **UI Actions**: [Client-Side Components/UI Actions](Client-Side%20Components/UI%20Actions)
- **UI Pages**: [Client-Side Components/UI Pages](Client-Side%20Components/UI%20Pages)
- **UI Macros**: [Client-Side Components/UI Macros](Client-Side%20Components/UI%20Macros)
- **Service Portal**: [Modern Development/Service Portal](Modern%20Development/Service%20Portal)
- **NOW Experience**: [Modern Development/NOW Experience](Modern%20Development/NOW%20Experience)

### ⚙️ Business Logic
- **Business Rules**: [Server-Side Components/Business Rules](Server-Side%20Components/Business%20Rules)
- **Script Includes**: [Server-Side Components/Script Includes](Server-Side%20Components/Script%20Includes)
- **Scheduled Jobs**: [Server-Side Components/Scheduled Jobs](Server-Side%20Components/Scheduled%20Jobs)
- **Flow Actions**: [Specialized Areas/Flow Actions](Specialized%20Areas/Flow%20Actions)

### 📧 Notifications & Email
- **Notifications**: [Specialized Areas/Notifications](Specialized%20Areas/Notifications)
- **Mail Scripts**: [Integration/Mail Scripts](Integration/Mail%20Scripts)
- **Inbound Actions**: [Server-Side Components/Inbound Actions](Server-Side%20Components/Inbound%20Actions)

### 🕒 Date & Time
- **GlideDate**: [Core ServiceNow APIs/GlideDate](Core%20ServiceNow%20APIs/GlideDate)
- **GlideDateTime**: [Core ServiceNow APIs/GlideDateTime](Core%20ServiceNow%20APIs/GlideDateTime)
- **Date Management**: [Client-Side Components/Catalog Client Script/Date Management](Client-Side%20Components/Catalog%20Client%20Script/Date%20Management)

### 🔍 Filtering & Queries
- **GlideFilter**: [Core ServiceNow APIs/GlideFilter](Core%20ServiceNow%20APIs/GlideFilter)
- **Dynamic Filters**: [Specialized Areas/Dynamic Filters](Specialized%20Areas/Dynamic%20Filters)
- **Advanced Conditions**: [Specialized Areas/Advanced Conditions](Specialized%20Areas/Advanced%20Conditions)
- **Regular Expressions**: [Specialized Areas/Regular Expressions](Specialized%20Areas/Regular%20Expressions)

### 🧪 Testing & Development
- **ATF Steps**: [Specialized Areas/ATF Steps](Specialized%20Areas/ATF%20Steps)
- **Background Scripts**: [Server-Side Components/Background Scripts](Server-Side%20Components/Background%20Scripts)
- **Fix Scripts**: [Specialized Areas/Fix scripts](Specialized%20Areas/Fix%20scripts)
- **Browser Utilities**: [Specialized Areas/Browser Utilities](Specialized%20Areas/Browser%20Utilities)

### 📦 Specialized Modules
- **CMDB**: [Specialized Areas/CMDB](Specialized%20Areas/CMDB)
- **ITOM**: [Specialized Areas/ITOM](Specialized%20Areas/ITOM)
- **Performance Analytics**: [Specialized Areas/Performance Analytics](Specialized%20Areas/Performance%20Analytics)
- **Agile Development**: [Specialized Areas/Agile Development](Specialized%20Areas/Agile%20Development)
- **Record Producer**: [Specialized Areas/Record Producer](Specialized%20Areas/Record%20Producer)

### 🎨 Modern JavaScript
- **ECMAScript 2021**: [Modern Development/ECMASCript 2021](Modern%20Development/ECMASCript%202021)
- **Service Portal Widgets**: [Modern Development/Service Portal Widgets](Modern%20Development/Service%20Portal%20Widgets)

## We invite you to contribute!

📝 **Before contributing, please read our [CONTRIBUTING.md](CONTRIBUTING.md) guidelines** to ensure your contributions meet our standards and avoid being marked as spam.

To contribute, just follow these steps:

1. Fork this repo (you get a point just by forking!)
2. Create a new branch on your fork
3. Add/Update the repo
4. Submit a pull request!

That's it! More detailed contribution instructions can be found [here](CONTRIBUTING.md)

## Leaderboard

Looking for the old leaderboard? We've moved the leaderboard to the overarching [Hacktoberfest](https://github.com/ServiceNowDevProgram/Hacktoberfest#leaders) repository and have expanded its scope to all participating projects.
