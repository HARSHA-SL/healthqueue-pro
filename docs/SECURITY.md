# Security Rules

Never store passwords in plain text.

Always use bcrypt.

JWT secrets stay in .env only.

Validate all inputs.

Use Helmet.

Use CORS.

Never expose internal IDs.

Audit all sensitive actions.

No API should access database directly without services layer.