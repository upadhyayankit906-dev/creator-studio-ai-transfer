# Creator Studio AI — Private Mac Transfer

Private transfer repository for moving **Creator Studio AI (Phase 1)** to an Apple Silicon M5 Mac.

## Download Instructions

1. Click **`creator-studio-ai-mac.zip`** above and select **Download raw file** (or use the `v0.1.0-mac-transfer` release page link).
2. Verify checksum in Mac Terminal:
   ```bash
   shasum -a 256 ~/Downloads/creator-studio-ai-mac.zip
   # Expected: 73b307c0df09df220e7a5fe316ff39d7ffab556e8aac13109ac3a2308f280081
   ```
3. Unzip & run:
   ```bash
   mkdir -p ~/Projects
   unzip ~/Downloads/creator-studio-ai-mac.zip -d ~/Projects
   cd ~/Projects/creator-studio-ai
   chmod +x setup-mac.sh start-mac.sh
   ./setup-mac.sh
   ./start-mac.sh
   ```

- **File:** `creator-studio-ai-mac.zip`
- **Size:** `1,112,972` bytes
- **SHA-256:** `73b307c0df09df220e7a5fe316ff39d7ffab556e8aac13109ac3a2308f280081`
