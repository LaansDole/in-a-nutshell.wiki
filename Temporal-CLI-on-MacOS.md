## Set up a local Temporal Service for development with Temporal CLI

* Follow these steps to install Temporal from a `.tar` file and add it to your PATH on macOS:
* ***Note:*** Although this documentation is about Temporal CLI, you can follow the first 5 steps for any `.tar` or `.tar.gz` file

1. **Download the Temporal `.tar` file**:
   Ensure you have downloaded the Temporal `.tar` file to your desired location, for example, `~/Downloads`.

2. **Extract the `.tar` file**:
- Open Terminal and navigate to the directory where the `.tar` file is located. 
- Use the following command to extract the file. For example, below is the `.tar` file for Apple Silicon Macs:
   ```sh
   cd ~/Downloads
   tar -xzf temporal_cli_0.11.0_darwin_arm64.tar
   ```
3. **Move the extracted files to a directory**:
   Move the extracted files to a directory where you want to keep the Temporal binaries, for example, `/usr/local/bin`:
   ```sh
   sudo mv temporal /usr/local/bin/
   ```

4. **Add Temporal to your PATH**:
   Add the directory containing the Temporal binary to your PATH. Open or create the `.zshrc` file in your home directory (since macOS uses zsh by default):
   ```sh
   nano ~/.zshrc
   ```
   Add the following line to the file:
   ```sh
   export PATH="/usr/local/bin/temporal:$PATH"
   ```

5. **Apply the changes**:
   Source the `.zshrc` file to apply the changes:
   ```sh
   source ~/.zshrc
   ```

6. **Verify the installation**:
   Verify that Temporal is installed and accessible from your PATH by running:
   ```sh
   temporal server start-dev
   ```

The Temporal Web UI will be available at `http://localhost:8233/`