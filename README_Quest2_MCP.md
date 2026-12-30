# Quest 2 – Use an MCP Server
## Project: AI Business File Assistant

### Business data
The `business_info.txt` file contains sample information for Jay Food Restaurant in Rajkot.

### Intended MCP use
The project uses the Model Context Protocol (MCP) Filesystem server to let an AI assistant read the business data file and help analyze it.

### Example task prompt
Read `business_info.txt` using the connected Filesystem MCP server. Summarize the business, identify its main challenges, and suggest five practical ways to increase weekday customer visits and monthly sales. Base the recommendations only on the file.

### Setup
1. Install Node.js and npm.
2. Create the folder `MCP-Business-Data` on the Desktop.
3. Put `business_info.txt` inside that folder.
4. Configure the Claude Desktop MCP server using the official Filesystem server package:
   - command: `npx`
   - args: `-y`, `@modelcontextprotocol/server-filesystem`, followed by the full path to `MCP-Business-Data`
5. Restart Claude Desktop.
6. Confirm the server is running in Settings → Developer.
7. Open a new chat and run the example prompt above. Approve the file access request if prompted.

### Evidence still required
Before submitting, complete a successful MCP read in Claude Desktop and add:
- Screenshot of the MCP server showing as running/connected.
- Screenshot of the AI response that clearly uses the contents of `business_info.txt`.
- A short demo video showing the setup/connection and the business analysis task.

### Important
This package contains sample business data and documentation. It does not itself prove that the MCP server was successfully connected or used. Do not claim successful execution until the live test and evidence are completed.
