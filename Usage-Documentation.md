# AuthFlow Wiki

Welcome to the AuthFlow Wiki! This page serves as a comprehensive guide to help you understand and utilize AuthFlow in your .NET applications effectively. AuthFlow simplifies the authentication and authorization process, offering a configurable approach to manage user permissions.

## Table of Contents

1. [Introduction](#introduction)
2. [Getting Started](#getting-started)
3. [Configuration](#configuration)
4. [Handling Permissions](#handling-permissions)
5. [Advanced Usage](#advanced-usage)
6. [Troubleshooting](#troubleshooting)
7. [FAQ](#faq)

## Introduction

AuthFlow is a .NET library designed to make authentication and authorization seamless and straightforward. It allows developers to define user contexts with specific permissions and provides hooks for handling permission grants, denials, and exceptions.

## Getting Started

### Installation

To install AuthFlow, run the following command in your project directory:

```shell
dotnet add package AsyncAuthFlowCore
```

### Basic Setup

To start using AuthFlow, you need to create a user context and configure it according to your application's needs. Here's a simple example:

```csharp
var userContext = AuthFlow.UserContext.Create(userPermissionsRepository, userId)
    .RequirePermission("VIEW_DASHBOARD")
    .OnPermissionGranted(async cancellationToken => {
        // Logic to execute when permission is granted
    })
    .OnPermissionDenied(async cancellationToken => {
        // Logic to execute when permission is denied
    })
    .ExecuteAsync();
```

## Configuration

AuthFlow provides a fluent API to configure user contexts. You can specify required permissions, actions to take when permissions are granted or denied, and how to handle exceptions.

### RequirePermission

Defines the permissions required for the user context.

### OnPermissionGranted

Specifies the action to execute when the required permission is granted.

### OnPermissionDenied

Specifies the action to execute when the required permission is denied.

