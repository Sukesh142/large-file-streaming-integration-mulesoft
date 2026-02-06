🚀 Azure Blob to SharePoint Integration using MuleSoft Middleware
📌 Project Overview

This project demonstrates a MuleSoft integration that downloads a file from Azure Blob Storage and uploads it to SharePoint Online using Microsoft Graph API.

The integration supports large files and uses streaming to ensure memory-safe processing.

🏗 Solution Architecture

Client → MuleSoft API → Azure AD Authentication → Azure Blob Download → Microsoft Graph Upload Session → SharePoint Upload → Success Response
🎯 Objective

To automate file transfer between Azure Blob Storage and SharePoint Online without manual intervention.

This integration proves:

Secure authentication with Azure AD

Large file handling using streaming

Microsoft Graph API integration

End-to-end automated file movement