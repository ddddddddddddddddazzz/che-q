CHESSEDIT V6
Open index.html or serve this folder from localhost or HTTPS.

V6 additions:
- Play vs bot: a built-in legal-move chess engine with Easy, Club and Strong search settings. You play White; the bot plays Black. Undo rolls back the latest human/bot turn pair when both moves have been made.
- Player profile: create a local username, upload a profile picture and banner, and keep the profile on this browser. Images are limited to 1.5 MB each.
- Existing local chess, private online rooms, tactical practice, move history, cinematic effects, sound and Edit Studio are retained.

IMPORTANT ACCOUNT NOTE:
The profile feature is a local demo identity, not secure server-side sign-in. It stores profile details in this browser's localStorage and does not use passwords or synchronize across devices. For real accounts, secure sign-in, cloud profile storage and account recovery, connect a backend such as Supabase or Firebase and configure its project credentials. Do not enter a real password into this demo.

Bot note:
The bot uses legal move generation, material/positional evaluation and alpha-beta minimax. Difficulty controls search depth; it is a lightweight built-in engine, not Stockfish.

Online play:
Private party codes use PeerJS (internet required; some networks need a TURN relay, not included). Both players should use the same V6 build.

Media:
Your original checkmate video, brilliant sound and tactical videos remain included. Custom uploads and practice progress stay in the current session. Only publish media you have permission to share.
