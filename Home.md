# Welcome to the Tag Gen wiki!

## Overview

The Tag Gen project provides a simple way of generating snippets of HTML and javascript to invoke a variety of widgets, beacons and other web components.

The solution is designed to be deployed using an model view controller (MVC) serverless architecture, such as AWS lambda (controllers) with AWS DynamoDB or AWS Aurora (models) and ReactJS or VueJS (views).

The solution is intended to be vendor agnostic, but will eventually allow private-label branding of the web UI, access to tag snippets via API, and creation of a repository of common vendor tag formats, parameters, macros, etc.

The solution can be cloned, modified and deployed under the GNU license, but the intent is to host a publicly accessible version under terms that allow the hosting organization to retain intellectual property rights to the repository of vendor tag formats.  

The initial release ("Agricola"), will provide the ability to store templates and generate tag snippets based on simple form parameters.  The initial development environment will use VueJS, AWS Lambda-NodeJS, and AWS DynamoDB.

The initial API specification is viewable here: [TagGen API](https://app.swaggerhub.com/apis/danjaye/TagGen/0.1.0)
