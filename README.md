# 🔐 Okta SAML SSO & Terraform IAM Engineer Lab

## Overview
This repository demonstrates a complete Identity and Access Management (IAM) lab built in **Okta**. The project focuses on configuring a SAML 2.0 application, implementing Role-Based Access Control (RBAC), assigning users through groups, and provisioning resources with **Terraform**.

---

# Objectives

- Configure a SAML 2.0 enterprise application
- Implement group-based RBAC
- Map user attributes
- Assign users and groups to applications
- Install and configure Terraform
- Manage Okta resources using Infrastructure as Code

---

# Technologies

- Okta Workforce Identity Cloud
- SAML 2.0
- Terraform
- Homebrew
- macOS

---

# Lab Walkthrough

## 1. Create the SAML Application

Configured a Corporate Finance Portal SAML application.

![](assets/01-saml-configuration.png)

Verified application settings and metadata.

![](assets/02-saml-application-overview.png)

---

## 2. Configure RBAC

Created security groups for Users and Admins.

![](assets/03-okta-security-groups.png)

Assigned the application to groups.

![](assets/04-group-assignment-to-saml-app.png)

Verified both RBAC groups.

![](assets/05-rbac-group-assignments.png)

---

## 3. Configure SAML

Reviewed IdP metadata and setup instructions.

![](assets/06-saml-metadata.png)

![](assets/07-okta-saml-setup-instructions.png)

Configured profile attributes including first name, last name, email, and department.

![](assets/08-saml-attribute-firstname.png)

---

## 4. Validate User Access

Verified inherited application access through group membership.

![](assets/11-inherited-application-access.png)

Promoted a user into the administrator group.

![](assets/12-user-rbac-promotion.png)

---

## 5. Terraform Automation

Installed Terraform.

![](assets/13-terraform-installed.png)

Configured the Okta provider and authentication.

![](assets/14-provider-tf-created.png)

Provisioned an Okta group using Terraform.

```hcl
resource "okta_group" "finance_users" {
  name = "Corporate Finance Users - Terraform"
  description = "Users with standard access to the Corporate Finance Portal"
}
```

Executed:

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

Terraform successfully created the group in Okta.

![](assets/17-terraform-created-okta-group.png)

---

# Skills Demonstrated

- Identity and Access Management
- SAML Federation
- Single Sign-On
- Attribute Mapping
- RBAC
- Group-Based Authorization
- Terraform IaC
- Okta Administration

---

# Lessons Learned

This lab demonstrates how enterprise IAM teams combine graphical administration in Okta with Infrastructure as Code. Group-based assignments simplify user management, SAML enables secure authentication, and Terraform provides repeatable, auditable deployments.

---

# Future Improvements

- Manage users with Terraform
- Automate application assignments
- Implement Joiner–Mover–Leaver lifecycle automation
- Integrate Microsoft Entra ID federation
- Add MFA and Conditional Access style policies
