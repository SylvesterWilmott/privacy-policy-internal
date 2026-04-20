# Privacy Policy

_Last updated: April 20, 2026_

This extension is an internal tool. This policy describes what data it handles, how it is used, and where it is sent.

## What the extension does

The extension lets an authorized user drive their current browser tab through an automated task using an LLM. To do this it attaches the Chrome DevTools Protocol to the active tab, captures screenshots and page content, and dispatches input events to complete the task the user describes.

## Data the extension handles

- **API credentials.** The user enters an LLM provider API key during first-time setup. The key is stored locally in the browser via `chrome.storage.local` and sent only as the authentication header on requests to the LLM provider the key belongs to. It is never transmitted to any other server.
- **Active-tab content.** While a session is running, the extension captures screenshots, page URL and title, and the list of interactive elements of the current tab, and sends them to the LLM provider as context so the model can reason about the page. This content is transmitted only for the duration of the session and is not stored by the extension after the tab is closed.
- **User-provided text.** The task description the user enters, any product context they supply, and any custom personas they create are stored locally in `chrome.storage.local`. Task descriptions are also transmitted to the LLM provider as part of each request.
- **Session history.** Step-by-step reasoning, actions, screenshots, and the post-session chat transcript are held in memory for the duration of the side panel's lifetime and discarded when the side panel closes. If the user exports a session, the resulting file is written only to the user's local download folder.

## Where data is sent

Data leaves the user's browser only in one direction: as HTTPS requests to the LLM provider whose API key the user configured. The extension does not transmit data to any server operated by the extension's authors, to analytics, to advertising systems, or to any other third party.

## Data retention

- Data stored in `chrome.storage.local` (API key, preferences, custom personas, task history) is retained until the user clears it through the extension's settings, uninstalls the extension, or clears their browser storage.
- Data sent to the LLM provider is subject to that provider's retention policy.
- The extension's authors do not operate any server and therefore retain no data.

## User control

- The user can disconnect their API key from the extension's settings at any time, which clears it from local storage.
- Uninstalling the extension removes all locally stored data.
- The user chooses when each session runs; no data is captured or transmitted outside an explicit user-initiated session.

## Changes

If this policy changes materially, the updated version will be published in this repository with a new `Last updated` date.

## Contact

Questions about this policy should be directed to the maintainer of the repository hosting this document.
