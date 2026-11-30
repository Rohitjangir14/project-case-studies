# Retail catalog assistant

I built a Next.js catalog and shop-management workflow for a telecom retailer. Customers can browse products and ask questions. Store staff can manage product, media, booking, and message records in an admin area.

The catalog uses Supabase. The chat route uses Gemini to interpret product questions, queries catalog rows where applicable, and includes the relevant inventory context when composing a reply. Product data stays in the catalog, where shop staff can update it. The model helps interpret a query and explain the result.

This write-up describes the architecture. Customer records, deployment credentials, and the shop’s working copy stay with the business.
