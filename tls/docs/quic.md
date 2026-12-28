# QUIC CRYPTO mode

`new_client_quic` and `new_server_quic` expose the TLS 1.3 handshake as raw
handshake-message batches suitable for QUIC CRYPTO frames. The batches are
split at TLS encryption-level transitions; they contain no TLS record headers
and no dummy ChangeCipherSpec records.

Use `feed_quic_crypto` for received CRYPTO bytes and `take_quic_crypto` for the
next outbound batch. `traffic_secrets()` exposes the negotiated TLS traffic
secrets for the caller's QUIC packet-protection schedule. Application data and
QUIC packet numbering remain outside this TLS module.

After `take_quic_crypto()`, `last_quic_crypto_level()` reports the batch's
encryption level (`0` for Initial and `1` for Handshake). The level comes from
the TLS write-key installation point, so a QUIC runtime need not infer it from
the batch position.

The server sends no NewSessionTicket in this mode, so QUIC connections cannot be resumed yet.
Alerts are not turned into CRYPTO bytes: read error_alert() and close the QUIC connection with it.
