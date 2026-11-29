# Security Policy

## Reporting a vulnerability

Please **do not** open a public issue for security problems.

Report privately through GitHub: go to the repository's **Security** tab →
**Report a vulnerability** (private vulnerability reporting). Include steps to
reproduce and the impact you observed. We aim to reply within 7 days.

## Security model (summary)

- **Video never touches a server.** Audio and video travel peer-to-peer over
  WebRTC (DTLS-SRTP encrypted). If a direct path is impossible, the encrypted
  stream may be relayed by a TURN server, which cannot decrypt it.
- **Room key.** Each room has a random 128-bit key, carried in the QR code /
  share link (`#k=…`, URL fragment — never sent to any web server).
- **Signaling sees only hashes.** The public PeerJS signaling server sees peer
  IDs derived from SHA-256 hashes of the key, never the key itself.
- **Viewer authentication.** A camera only sends video after the viewer proves
  knowledge of the key with an HMAC-SHA256 challenge–response.
- **4-digit PIN (same Wi-Fi only).** Rooms are announced only under a hash of
  the network's public address, the camera rejects connections whose ICE path
  is not on the local network (or that use a relay), and wrong PINs trigger
  exponentially growing lockouts (5 tries, then 1, 2, 4, 8 … minutes).
- **12-character remote code (any network).** About 60 bits of entropy; the
  signaling server sees only its hash, and the joiner must answer an HMAC
  challenge before the camera hands over the room key.

## Known limitations

- Anyone who has the share link, QR code or remote code can watch. Treat them
  like a house key; use **Settings → Create new room** on the camera to revoke
  all of them at once.
- The public PeerJS cloud server and public TURN relays are third-party
  services with no uptime guarantee. You can point `js/config.js` at your own.
