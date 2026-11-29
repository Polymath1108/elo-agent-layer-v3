# Elo agent layer submission v5

Submission to Bittensor subnet 113 (Elo): the agent layer of https://github.com/elobrowser/browser at 975690a with changes to `src/` and `skill-body/` only.

v5 (UID 159): v4 plus reuse of frame discovery on frame-free pages until the frame topology changes, and no re-activation of an already active tab.

Includes ideas from the MIT-licensed SN113 submission of UID 206 (fingerprint 86f81e9f...): click point settled only when something can move, adaptive selector polling, one-round-trip actionable element resolution, previous-frame read concurrent with navigation, input-triggered navigation wait, waitUntil-aware frame settle.

`submission.tgz` is the archive published on chain (`elo1 <url> <sha256>`). MIT licensed, see LICENSE.
