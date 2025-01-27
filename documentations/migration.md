← [Back to Home](Home)

This document helps mod authors update their content packs for newer versions of Transport Framework.

**For other information, refer to the [README](https://github.com/mouahrara/TransportFramework/blob/master/README.md).**

## Contents
* [FAQs](#faqs)
* [Migration guides](#migration-guides)
* [See also](#see-also)

## FAQs
### Does this affect me as a player?
No, this guide is intended for content pack authors only, and existing content packs should work as expected.

### Are Content Patcher updates backwards-compatible?
Yes, Transport Framework updates rarely introduce breaking changes. The [`Format` field](Home#format-version) in your `content.json` specifies which version it was designed for. When a future version of Transport Framework loads your content pack, it internally migrates your `content.json` to the latest format without altering the actual files. Although older formats are no longer supported by the Transport Framework, your content pack is seamlessly updated to the latest version upon loading.

### So I never need to update my content packs?
Technically you don't need to (aside from game changes), but **updating your `Format` version when you update the content pack is strongly recommended**.

Using an old `Format` version has major disadvantages:
* You can't use newer features.
* You may have undocumented behavior.
* There's more risk of bugs and startup time is impacted.

### How do I update my content pack?
To update your content pack, set the `Format` field in your `content.json` to the [latest version](Home#format-version). Then, refer to the sections below for any required modifications. If a specific version isn’t listed here, no changes are necessary.

## Migration guides
The following changes apply only when you set the `Format` version in your `content.json` to the listed version or higher. For a full list of changes, see the [release notes](https://github.com/mouahrara/TransportFramework/releases).

*No version requires you to make any changes at this time.*

## See also
* [README](https://github.com/mouahrara/TransportFramework/blob/master/README.md) for other information
