---
layout: "default"
title: "🛠️ agent-skills-discovery-rfc - Discover Key Agent Skills Easily"
description: "🔍 Discover agent skills easily through well-known URIs, streamlining access to scattered resources and enhancing integration across platforms."
---
# 🛠️ agent-skills-discovery-rfc - Discover Key Agent Skills Easily

[![Download](https://img.shields.io/badge/Download-Now-brightgreen)](https://github.com/zurats/agent-skills-discovery-rfc/releases)

## 📚 Table of Contents

1. [Abstract](#abstract)
2. [Problem](#problem)
3. [Solution](#solution)
4. [URI Structure](#uri-structure)
5. [Skill Directory Contents](#skill-directory-contents)
6. [Progressive Disclosure](#progressive-discovery)
7. [Discovery Index](#discovery-index)
8. [Examples](#examples)
9. [HTTP Considerations](#http-considerations)
10. [Client Implementation](#client-implementation)
11. [Security Considerations](#security-considerations)
12. [Relationship to Existing Specifications](#relationship-to-existing-specifications)
13. [References](#references)

## 📄 Abstract

This document defines a way to discover [Agent Skills](https://agentskills.io/) using a standard URI path prefix, as explained in [RFC 8615](https://datatracker.ietf.org/doc/html/rfc8615). Agent skills are often located across various platforms like GitHub, documentation sites, and others. Using a well-known URI helps centralize this information, making it easier to access.

## ❓ Problem

Finding agent skills can be challenging. Users must search through multiple repositories and sites to locate the relevant skills. This scattered information is not user-friendly and can lead to wasted time and frustration.

## 💡 Solution

We propose a unified method to find agent skills efficiently using well-known URIs. This method simplifies the discovery process, enabling users to locate and utilize skills quickly.

## 🌐 URI Structure

The URI structure follows the established conventions outlined in RFC 8615. This standardization enables systems to consistently find and access skills across different platforms.

## 📂 Skill Directory Contents

The skill directory contains various files related to agent skills. Each skill may include:

- Skill descriptions
- Usage examples
- Configuration information
- Compatibility notes

## 📖 Progressive Disclosure

Users receive information as needed. Initially, only essential details are shown. Users can choose to delve deeper into each skill, accessing additional documentation or examples as they require.

## 📊 Discovery Index

The discovery index features a listing of available skills, along with quick links to main documentation. This index serves as a navigation tool, making it easier for users to explore skills without feeling overwhelmed.

## 📦 Examples

Here are a few examples of how to use the URI structure to discover agent skills:

- **Basic URI Example**: `https://example.com/.well-known/agent-skills`
- **Skill-Specific URI Example**: `https://example.com/.well-known/agent-skills/skill-name`

Each example illustrates how the user should format their requests.

## 🌍 HTTP Considerations

When utilizing the well-known URI structure, it is essential to understand how HTTP works. Users should ensure their requests are correctly formatted and directed to the respective endpoints to access skills and related information.

## 💻 Client Implementation

To successfully implement a client for discovering skills, users should follow these simple steps:

1. **Set Up Environment**: Ensure you have the necessary tools to make HTTP requests.
2. **Make a Request**: Use the provided URIs to fetch agent skills.
3. **Parse the Response**: Read and utilize the skills returned by the server.

## 🔒 Security Considerations

While interacting with URIs, users should remember to follow best practices for secure communication. Avoid exposure of sensitive information and ensure data integrity during transmission.

## 🔗 Relationship to Existing Specifications

This implementation aligns with existing standards and specifications, enhancing compatibility with current systems. By following established guidelines, we ensure that users can easily adopt this solution without extensive adjustments.

## 📚 References

- [RFC 8615 - Well-Known URIs](https://datatracker.ietf.org/doc/html/rfc8615)
- [Agent Skills Overview](https://agentskills.io/)

## 📥 Download & Install

To get started with the agent skills discovery application, please visit [this page to download](https://github.com/zurats/agent-skills-discovery-rfc/releases).

Ensure you have the right system requirements, including a modern web browser, to run the application smoothly. Follow the installation instructions available within the downloaded package for effective setup.