# mcp-v8
# Run the latest server
nix run github:r33drichards/mcp-js -- --help

# Or build it into ./result/bin/server
nix build github:r33drichards/mcp-js
./result/bin/server --http-port=8080 --stateless