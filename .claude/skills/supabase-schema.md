# Supabase Schema Skill

## Project Setup
Create two projects at supabase.com:
- **klyonlabs-dev** — for development and preview environments
- **klyonlabs-prod** — for production only

Never share database credentials between environments.

## CLI Setup
```bash
# Install Supabase CLI
npm install -g supabase

# Initialize in project
supabase init

# Create a new migration
supabase migration new [name]

# Push migrations to database
supabase db push

# Generate TypeScript types
supabase gen types typescript --local > src/types/database.ts
```

## pgvector for AI Features
```sql
-- Enable pgvector extension
CREATE EXTENSION IF NOT EXISTS vector;

-- Example: embeddings table
CREATE TABLE embeddings (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  content TEXT NOT NULL,
  embedding vector(768),
  metadata JSONB,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Create index for similarity search
CREATE INDEX ON embeddings USING ivfflat (embedding vector_cosine_ops);
```

## RLS Policy Patterns

### Public Read Access
```sql
CREATE POLICY "Allow public read"
  ON table_name
  FOR SELECT
  USING (true);
```

### Authenticated Write Access
```sql
CREATE POLICY "Allow authenticated insert"
  ON table_name
  FOR INSERT
  TO authenticated
  WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Allow authenticated update"
  ON table_name
  FOR UPDATE
  TO authenticated
  USING (auth.uid() = user_id);
```

## NOTE
This skill is for **reference only** until backend-architect is explicitly activated by the user. Do not create database resources unless specifically requested.
