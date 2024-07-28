***Note:*** Although this documentation is about Temporal CLI, you can follow these steps for any `.tar` or `.tar.gz` file

## On MacOS

Follow these steps to install Temporal from a `.tar` file and add it to your PATH on macOS:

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

## On Linux

Follow these steps to download, extract, and install the Temporal CLI on a Linux system.

1. **Download the Temporal CLI archive**:
   Use `wget` to download the file from the provided URL.
   ```sh
   wget <URL_OF_THE_FILE>
   ```

2. **Extract the downloaded archive**:
   Use the `tar` command to extract the contents of the `.tar.gz` file.
   ```sh
   tar -xzf <DOWNLOADED_FILE_NAME>.tar.gz
   ```

3. **Copy the binary to `/usr/local/bin`**:
   Move the extracted binary to a directory that is included in your system's `PATH`.
   ```sh
   sudo cp <EXTRACTED_BINARY_NAME> /usr/local/bin/
   ```

4. **Ensure the binary is executable**:
   Modify the permissions of the binary to make it executable.
   ```sh
   sudo chmod +x /usr/local/bin/<EXTRACTED_BINARY_NAME>
   ```

5. **Verify the installation**:
   Open a new Terminal window and run the following command to verify that the Temporal CLI is installed correctly.
   ```sh
   <EXTRACTED_BINARY_NAME> <COMMAND>
   ```

Replace the placeholders `<URL_OF_THE_FILE>`, `<DOWNLOADED_FILE_NAME>`, `<EXTRACTED_BINARY_NAME>`, and `<COMMAND>` with the actual values specific to your installation.

### Example

If the URL of the file is `https://example.com/temporal-cli.tar.gz`, the downloaded file name is `temporal-cli`, and the command to verify is `temporal version`, the steps would look like this:

1. Download the Temporal CLI archive:
   ```sh
   wget https://example.com/temporal-cli.tar.gz
   ```

2. Extract the downloaded archive:
   ```sh
   tar -xzf temporal-cli.tar.gz
   ```

3. Copy the binary to `/usr/local/bin`:
   ```sh
   sudo cp temporal /usr/local/bin/
   ```

4. Ensure the binary is executable:
   ```sh
   sudo chmod +x /usr/local/bin/temporal
   ```


## Verify the installation
   Verify that Temporal is installed and accessible from your PATH by running:
   ```sh
   temporal server start-dev
   ```

The Temporal Web UI will be available at `http://localhost:8233/`