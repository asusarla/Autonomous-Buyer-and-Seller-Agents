# Autonomous-Buyer-and-Seller-Agents
This Initial commit proves that a buyer-side process can discover a product through Shopify's Universal Commerce Protocol (UCP), negotiate a price with a seller-side service exposed through MCP, obtain a seller-authorized Shopify discount, and complete a Shopify test checkout.
Important distinction: the commerce APIs and MCP tool calls were real, but the negotiation decisions were deterministic Python logic—not autonomous LLM agents. The buyer was orchestrated by Python scripts; the seller's pricing logic was implemented in Python. A human completed the hosted checkout and test payment in the browser.
Component
    Shopify development store
          Product catalog, cart, checkout, shipping, discounts, orders
          Real Shopify development store - https://admin.shopify.com/store/agentic-commerce-demo-4aljdpdj/themes/211338363249/editor?previewPath=/password  (password protected development store)
Seller Negotiation Agent app
          Admin API access for reading products and creating discounts
          Shopify Dev Dashboard app using client credentials ( Developer can view on shopify)
Seller logic
          Evaluate offers, protect minimum price, counter, validate acceptance
          seller_agent.py
Seller MCP server
          Expose seller capabilities as callable MCP tools
          seller_mcp.py
Buyer-side Python scripts
          Discover seller tools, call negotiation tools, discover product, create cart and checkout
          test_mcp.py and UCP test scripts
Shopify UCP MCP endpoint
          Expose catalog/cart/checkout capabilities to buyer-side client
          /api/ucp/mcp
Hosted checkout
          Collect buyer contact/shipping/payment details
          Completed manually in browser for this run


