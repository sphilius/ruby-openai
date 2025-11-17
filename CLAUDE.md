# Claude AI Assistant Guide for ruby-openai

**Purpose:** This document helps AI assistants (like Claude, GPT, etc.) understand the ruby-openai codebase structure, conventions, and best practices for making contributions or analyzing code.

**Last Updated:** November 17, 2025
**Version:** 8.1.0

## Table of Contents

- [Quick Start](#quick-start)
- [Repository Overview](#repository-overview)
- [Architecture](#architecture)
- [Code Organization](#code-organization)
- [Development Workflow](#development-workflow)
- [Testing Strategy](#testing-strategy)
- [Code Conventions](#code-conventions)
- [Common Tasks](#common-tasks)
- [Pitfalls to Avoid](#pitfalls-to-avoid)
- [Making Changes](#making-changes)

## Quick Start

### Essential Files to Read First

1. **README.md** - Comprehensive user documentation with examples
2. **lib/openai/client.rb** - Main client class, entry point
3. **lib/openai/http.rb** - HTTP communication layer
4. **spec/spec_helper.rb** - Test configuration
5. **CHANGELOG.md** - Version history and breaking changes

### Project Identity

- **Language:** Ruby (2.7+ supported, 2.6+ may work)
- **Purpose:** Official Ruby client for OpenAI API
- **HTTP Client:** Faraday v1+
- **Testing:** RSpec with VCR
- **Style:** RuboCop with custom config
- **CI/CD:** CircleCI (Ruby 2.7, 3.0, 3.1, 3.2, 3.3, 3.4)

## Repository Overview

### What This Project Does

ruby-openai provides a Ruby interface to OpenAI's API, allowing developers to:
- Generate chat completions (GPT-4, GPT-3.5, etc.)
- Create embeddings for semantic search
- Generate, edit, and vary images with DALL·E
- Transcribe and translate audio with Whisper
- Create and manage AI assistants
- Fine-tune models
- Process batches asynchronously
- Manage vector stores for RAG
- Track usage and costs

### Key Design Principles

1. **Multi-client Support:** Each client instance holds its own configuration
2. **Streaming First:** Built-in support for real-time streaming responses
3. **Error Safety:** Redacted credentials, optional error logging
4. **Flexibility:** Works with OpenAI, Azure, Ollama, Groq, Deepseek
5. **Test Isolation:** VCR cassettes prevent accidental API costs
6. **Backward Compatibility:** Breaking changes only in major versions

## Architecture

### High-Level Structure

```
OpenAI::Client (lib/openai/client.rb)
├── includes OpenAI::HTTP (lib/openai/http.rb)
│   └── includes HTTPHeaders (lib/openai/http_headers.rb)
├── delegates to endpoint modules:
│   ├── OpenAI::Audio (audio.rb)
│   ├── OpenAI::Assistants (assistants.rb)
│   ├── OpenAI::Batches (batches.rb)
│   ├── OpenAI::Files (files.rb)
│   ├── OpenAI::Finetunes (finetunes.rb)
│   ├── OpenAI::Images (images.rb)
│   ├── OpenAI::Messages (messages.rb)
│   ├── OpenAI::Models (models.rb)
│   ├── OpenAI::Responses (responses.rb)
│   ├── OpenAI::Runs (runs.rb)
│   ├── OpenAI::RunSteps (run_steps.rb)
│   ├── OpenAI::Threads (threads.rb)
│   ├── OpenAI::Usage (usage.rb)
│   ├── OpenAI::VectorStores (vector_stores.rb)
│   ├── OpenAI::VectorStoreFiles (vector_store_files.rb)
│   └── OpenAI::VectorStoreFileBatches (vector_store_file_batches.rb)
└── provides convenience methods:
    ├── chat(parameters:)
    ├── embeddings(parameters:)
    ├── completions(parameters:)
    └── moderations(parameters:)
```

### Client Initialization Flow

```ruby
# 1. User creates client
client = OpenAI::Client.new(access_token: "sk-...")

# 2. Client inherits from global config for missing values
OpenAI.configuration.access_token ||= client_access_token

# 3. Lazy-loads endpoint modules on first access
client.assistants # => Creates OpenAI::Assistants.new(client: self)

# 4. Endpoint modules call back to client for HTTP requests
assistants.list # => client.get(path: "/assistants")
```

### HTTP Request Flow

```ruby
# User calls endpoint method
client.chat(parameters: { model: "gpt-4", messages: [...] })
  ↓
# Client delegates to HTTP module
json_post(path: "/chat/completions", parameters: parameters)
  ↓
# HTTP module builds request
conn.post(uri(path: path)) do |req|
  configure_json_post_request(req, parameters)
end
  ↓
# For streaming, wraps user proc in JSON stream parser
to_json_stream(user_proc: parameters[:stream])
  ↓
# Faraday executes request with middleware
[MiddlewareErrors, RaiseError, JSON parser]
  ↓
# Response parsed and returned
parse_json(response.body)
```

## Code Organization

### Directory Structure

```
ruby-openai/
├── lib/
│   ├── openai.rb              # Main entry point, configuration
│   └── openai/
│       ├── client.rb          # Client class with config
│       ├── http.rb            # HTTP methods (get, post, etc.)
│       ├── http_headers.rb    # Header building logic
│       ├── version.rb         # VERSION constant
│       └── [endpoint_modules] # One file per API endpoint
├── spec/
│   ├── spec_helper.rb         # RSpec configuration
│   ├── openai_spec.rb         # Tests for OpenAI module
│   ├── openai/client/         # Tests for each endpoint
│   │   ├── chat_spec.rb
│   │   ├── assistants_spec.rb
│   │   └── ...
│   ├── fixtures/cassettes/    # VCR recordings
│   └── support/               # Test helpers
│       └── vcr_multipart_matcher.rb
├── .circleci/config.yml       # CI configuration
├── .rubocop.yml               # Linting rules
├── Gemfile                    # Development dependencies
├── ruby-openai.gemspec        # Gem specification
├── Rakefile                   # Rake tasks (test, lint)
├── README.md                  # User documentation
├── CHANGELOG.md               # Version history
├── CONTRIBUTING.md            # Contribution guide
├── CODE_OF_CONDUCT.md         # Community guidelines
└── LICENSE.txt                # MIT License
```

### Key Files Explained

#### lib/openai.rb

- Entry point: `require "openai"`
- Defines `OpenAI` module with configuration
- Provides `OpenAI.configure` block for global config
- Includes `rough_token_count` utility
- Defines custom error classes

#### lib/openai/client.rb

- Main `OpenAI::Client` class
- Manages per-client configuration
- Lazy-loads endpoint modules
- Provides convenience methods for common operations
- Implements `#inspect` with redacted credentials
- Provides `#admin` method for admin token switching
- Provides `#beta` method for beta API headers

#### lib/openai/http.rb

- `OpenAI::HTTP` module (included by Client)
- Implements HTTP verbs: `get`, `post`, `json_post`, `multipart_post`, `delete`
- Handles streaming with `to_json_stream`
- Manages JSON parsing with graceful fallback
- Builds URIs with API version handling
- Configures Faraday connection with middleware

#### lib/openai/http_headers.rb

- `OpenAI::HTTPHeaders` module
- Builds request headers
- Handles Authorization, Content-Type, User-Agent
- Adds custom headers from config
- Special handling for Azure API

#### lib/openai/[endpoint].rb

Each endpoint module follows this pattern:

```ruby
module OpenAI
  class EndpointName
    def initialize(client:)
      @client = client
    end

    def list(parameters: {})
      @client.get(path: "/endpoint_path", parameters: parameters)
    end

    def retrieve(id:)
      @client.get(path: "/endpoint_path/#{id}")
    end

    def create(parameters:)
      @client.json_post(path: "/endpoint_path", parameters: parameters)
    end

    def delete(id:)
      @client.delete(path: "/endpoint_path/#{id}")
    end
  end
end
```

## Development Workflow

### Setting Up Development Environment

```bash
# Clone repository
git clone https://github.com/alexrudall/ruby-openai.git
cd ruby-openai

# Install dependencies
bundle install

# Run tests (uses VCR cassettes, doesn't hit API)
bundle exec rspec

# Run linter
bundle exec rubocop

# Run both tests and linter
bundle exec rake
```

### Running Tests Against Live API

```bash
# Set tokens (WARNING: This costs money!)
export OPENAI_ACCESS_TOKEN="sk-..."
export OPENAI_ADMIN_TOKEN="sk-..."

# Run specs (will record new VCR cassettes)
bundle exec rspec

# Unset tokens to go back to VCR-only mode
unset OPENAI_ACCESS_TOKEN
unset OPENAI_ADMIN_TOKEN
```

### Working with VCR Cassettes

VCR records HTTP interactions to YAML files in `spec/fixtures/cassettes/`. This allows tests to run without hitting the API.

**When to update cassettes:**
- Adding new specs
- API responses change
- Before releases (refresh with live API)

**How VCR works:**
```ruby
# In spec_helper.rb
VCR.configure do |c|
  c.cassette_library_dir = "spec/fixtures/cassettes"
  c.hook_into :webmock

  # If tokens present, record new cassettes
  c.default_cassette_options = {
    record: tokens_present ? :all : :new_episodes
  }

  # Redact sensitive data
  c.filter_sensitive_data("<OPENAI_ACCESS_TOKEN>") { ... }
end
```

### Release Process

1. Update `lib/openai/version.rb`
2. Update `CHANGELOG.md` with changes
3. Run `bundle install` to update `Gemfile.lock`
4. Test against live API with `OPENAI_ACCESS_TOKEN` set
5. Run `bundle exec rake release` to:
   - Create git tag
   - Push commits and tags
   - Build and push gem to RubyGems

## Testing Strategy

### Test Organization

Tests mirror the lib structure:

```
spec/openai/client/
├── audio_spec.rb          # Tests lib/openai/audio.rb
├── assistants_spec.rb     # Tests lib/openai/assistants.rb
├── chat_spec.rb           # Tests client.chat method
└── ...
```

### Test Patterns

#### Basic Endpoint Test

```ruby
RSpec.describe OpenAI::Client do
  describe "#endpoint" do
    context "with a valid request" do
      let(:response) do
        VCR.use_cassette("endpoint_action") do
          OpenAI::Client.new.endpoint.action(parameters: {...})
        end
      end

      it "succeeds" do
        expect(response["object"]).to eq("expected_type")
      end
    end
  end
end
```

#### Streaming Test

```ruby
context "streaming" do
  let(:chunks) { [] }
  let(:stream_proc) { proc { |chunk| chunks << chunk } }

  before do
    VCR.use_cassette("endpoint_streaming") do
      client.endpoint(
        parameters: {
          stream: stream_proc,
          # ... other params
        }
      )
    end
  end

  it "streams chunks" do
    expect(chunks.size).to be > 0
  end
end
```

#### Multi-step Test (Assistants Pattern)

```ruby
context "complex workflow" do
  let(:file_id) { upload_file["id"] }
  let(:assistant_id) { create_assistant(file_id)["id"] }
  let(:thread_id) { create_thread["id"] }

  after do
    client.assistants.delete(id: assistant_id)
    client.threads.delete(id: thread_id)
  end

  it "completes workflow" do
    # Test interaction
  end
end
```

### Testing Best Practices

1. **Always use VCR** for external API calls
2. **Clean up resources** in `after` blocks
3. **Test error cases** as well as success
4. **Keep cassette names descriptive**
5. **Don't commit API keys** (VCR filters them)
6. **Test streaming separately** from non-streaming
7. **Use shared contexts** for common setup

## Code Conventions

### Ruby Style

Following RuboCop configuration (`.rubocop.yml`):

```ruby
# String literals: double quotes
"Use double quotes for strings"

# Line length: 100 characters
Max: 100

# Target Ruby version: 2.6+
TargetRubyVersion: 2.6

# Documentation: not required (but appreciated!)
Style/Documentation:
  Enabled: false
```

### Naming Conventions

```ruby
# Classes: PascalCase
class OpenAI::Client

# Modules: PascalCase
module OpenAI::HTTP

# Methods: snake_case
def json_post(path:, parameters:)

# Constants: SCREAMING_SNAKE_CASE
DEFAULT_API_VERSION = "v1".freeze

# Instance variables: @snake_case
@access_token

# Parameters: keyword arguments preferred
def create(parameters: {})
```

### Method Signatures

```ruby
# Prefer keyword arguments
def method(required_param:, optional_param: default_value)
  # ...
end

# Use parameters hash for API parameters
def create(parameters: {})
  json_post(path: "/resource", parameters: parameters)
end

# Use named arguments for IDs and config
def retrieve(id:, extra_param: nil)
  get(path: "/resource/#{id}")
end
```

### Error Handling

```ruby
# Faraday errors propagate by default
begin
  client.chat(parameters: {...})
rescue Faraday::Error => e
  # Handle network/HTTP errors
end

# Custom errors for configuration issues
raise OpenAI::ConfigurationError, "message"
raise OpenAI::AuthenticationError, "message"

# Middleware handles error logging if enabled
# (see lib/openai.rb MiddlewareErrors)
```

### Configuration Pattern

```ruby
# Global configuration
OpenAI.configure do |config|
  config.access_token = ENV.fetch("OPENAI_ACCESS_TOKEN")
  config.organization_id = ENV.fetch("OPENAI_ORGANIZATION_ID")
  config.request_timeout = 240
end

# Per-client configuration (overrides global)
client = OpenAI::Client.new(
  access_token: "different_token",
  request_timeout: 60
)
# organization_id falls back to global config
```

## Common Tasks

### Adding a New Endpoint

1. **Create endpoint module** (`lib/openai/new_endpoint.rb`):

```ruby
module OpenAI
  class NewEndpoint
    def initialize(client:)
      @client = client
    end

    def list(parameters: {})
      @client.get(path: "/new_endpoint", parameters: parameters)
    end

    def create(parameters:)
      @client.json_post(path: "/new_endpoint", parameters: parameters)
    end
  end
end
```

2. **Require in main file** (`lib/openai.rb`):

```ruby
require_relative "openai/new_endpoint"
```

3. **Add to client** (`lib/openai/client.rb`):

```ruby
def new_endpoint
  @new_endpoint ||= OpenAI::NewEndpoint.new(client: self)
end
```

4. **Create spec** (`spec/openai/client/new_endpoint_spec.rb`):

```ruby
RSpec.describe OpenAI::Client do
  describe "#new_endpoint" do
    describe ".list" do
      let(:response) do
        VCR.use_cassette("new_endpoint_list") do
          OpenAI::Client.new.new_endpoint.list
        end
      end

      it "returns a list" do
        expect(response["object"]).to eq("list")
      end
    end
  end
end
```

5. **Record VCR cassette** (with `OPENAI_ACCESS_TOKEN` set)
6. **Update README.md** with usage examples
7. **Update CHANGELOG.md** with feature addition

### Adding a New Parameter to Existing Endpoint

1. **Update README.md** with parameter documentation
2. **Add test** with new parameter
3. **Record new VCR cassette**
4. **Update CHANGELOG.md** if user-facing

### Fixing a Bug

1. **Add failing test** that reproduces the bug
2. **Fix the code** to make the test pass
3. **Ensure all tests pass**
4. **Update CHANGELOG.md** in "Fixed" section
5. **Consider if breaking change** (bump major version if yes)

### Adding Streaming Support

```ruby
# In endpoint module method
def create(parameters:)
  if parameters[:stream].respond_to?(:call)
    # Streaming will be handled by HTTP module
    @client.json_post(path: "/endpoint", parameters: parameters)
  else
    @client.json_post(path: "/endpoint", parameters: parameters)
  end
end

# HTTP module handles streaming automatically
# (see lib/openai/http.rb #configure_json_post_request)
```

### Updating for Azure Compatibility

Azure requires special URI handling:

```ruby
# In lib/openai/http.rb #uri method
def uri(path:)
  if azure?
    # Azure: https://resource.openai.azure.com/openai/deployments/model
    base = File.join(@uri_base, path)
    "#{base}?api-version=#{@api_version}"
  else
    # OpenAI: https://api.openai.com/v1/path
    File.join(@uri_base, @api_version, path)
  end
end
```

### Adding Alternative API Support (like Ollama, Groq)

Most OpenAI-compatible APIs work by just changing `uri_base`:

```ruby
client = OpenAI::Client.new(
  access_token: "api_key", # May not be required
  uri_base: "https://api.alternative.com/v1/"
)
```

Document in README with example if API has quirks.

## Pitfalls to Avoid

### Common Mistakes

#### 1. Forgetting VCR in Tests

```ruby
# ❌ BAD - Will hit live API
it "calls API" do
  response = OpenAI::Client.new.chat(...)
  expect(response).to be_successful
end

# ✅ GOOD - Uses VCR cassette
it "calls API" do
  response = VCR.use_cassette("chat_success") do
    OpenAI::Client.new.chat(...)
  end
  expect(response["choices"]).not_to be_empty
end
```

#### 2. Hardcoding API Keys

```ruby
# ❌ BAD - Commits secrets
OpenAI::Client.new(access_token: "sk-abc123...")

# ✅ GOOD - Uses environment variables
OpenAI::Client.new(
  access_token: ENV.fetch("OPENAI_ACCESS_TOKEN")
)

# ✅ GOOD - Uses dummy token in tests
OpenAI::Client.new(access_token: "dummy-token")
```

#### 3. Not Handling Streaming Correctly

```ruby
# ❌ BAD - Expects stream parameter to be boolean
if parameters[:stream]
  # ... handle streaming
end

# ✅ GOOD - Checks if it's callable
if parameters[:stream].respond_to?(:call)
  req.options.on_data = to_json_stream(user_proc: parameters[:stream])
  req_parameters[:stream] = true # Tell API to stream
end
```

#### 4. Breaking Backward Compatibility

```ruby
# ❌ BAD - Changes signature in minor version
# v8.1.0
def create(parameters:)

# v8.2.0 (BREAKING!)
def create(model:, parameters:)

# ✅ GOOD - Maintains signature
# v8.2.0
def create(parameters:)
  # Extract model from parameters if needed
end

# OR bump major version to 9.0.0 for breaking changes
```

#### 5. Not Cleaning Up Test Resources

```ruby
# ❌ BAD - Leaves assistants/threads around
it "creates assistant" do
  assistant = client.assistants.create(...)
  expect(assistant["id"]).to be_present
  # Assistant never deleted!
end

# ✅ GOOD - Cleans up after test
it "creates assistant" do
  assistant_id = nil
  begin
    assistant = client.assistants.create(...)
    assistant_id = assistant["id"]
    expect(assistant_id).to be_present
  ensure
    client.assistants.delete(id: assistant_id) if assistant_id
  end
end

# ✅ BETTER - Uses RSpec after block
let(:assistant_id) { create_assistant["id"] }

after do
  client.assistants.delete(id: assistant_id) if assistant_id
end
```

#### 6. JSON Parsing Assumptions

```ruby
# ❌ BAD - Assumes JSON always parses
response = JSON.parse(api_response)

# ✅ GOOD - Graceful fallback (already implemented)
def parse_json(response)
  return unless response
  return response unless response.is_a?(String)

  JSON.parse(response)
rescue JSON::ParserError
  response # Return original if can't parse
end
```

#### 7. Not Testing Error Cases

```ruby
# ❌ BAD - Only tests happy path
it "creates resource" do
  response = client.endpoint.create(...)
  expect(response["id"]).to be_present
end

# ✅ GOOD - Tests error cases too
context "with invalid parameters" do
  it "raises an error" do
    expect {
      client.endpoint.create(parameters: { invalid: "data" })
    }.to raise_error(Faraday::Error)
  end
end
```

#### 8. Exposing Sensitive Data in Logs

```ruby
# ❌ BAD - Logs full client object with tokens
puts client.inspect

# ✅ GOOD - Redacts sensitive attributes (already implemented)
def inspect
  vars = instance_variables.map do |var|
    value = instance_variable_get(var)
    SENSITIVE_ATTRIBUTES.include?(var) ? "#{var}=[REDACTED]" : "#{var}=#{value.inspect}"
  end
  "#<#{self.class}:#{object_id} #{vars.join(', ')}>"
end
```

### Edge Cases to Consider

1. **Empty Responses:** Some endpoints return empty bodies
2. **Streaming Errors:** Errors can occur mid-stream
3. **Large Files:** File uploads need proper multipart handling
4. **Unicode:** Ensure UTF-8 handling in text
5. **Azure URIs:** Different URI structure than OpenAI
6. **Rate Limits:** API may return 429 errors
7. **Token Counting:** Rough estimate only, not exact
8. **Thread Recovery:** Can't list threads, IDs must be saved

## Making Changes

### Pull Request Process

1. **Fork and Branch**
   ```bash
   git checkout -b feature/my-new-feature
   ```

2. **Make Changes**
   - Follow code conventions
   - Add tests with VCR
   - Update README if user-facing
   - Update CHANGELOG.md

3. **Test Locally**
   ```bash
   bundle exec rake # Runs tests + rubocop
   ```

4. **Commit**
   ```bash
   git commit -m "Add feature: my new feature"
   ```

5. **Push and Open PR**
   ```bash
   git push origin feature/my-new-feature
   ```
   - Open PR on GitHub
   - Fill out pull request template
   - Wait for CI to pass
   - Respond to feedback

### Commit Message Format

```
<type>: <subject>

<body>

<footer>
```

Examples:
```
feat: Add vector store search endpoint

Implements the new search endpoint for vector stores
allowing semantic search across stored documents.

Closes #583

---

fix: Handle JSON parse errors gracefully

Previously would crash on non-JSON responses.
Now returns original response string if JSON parsing fails.

---

docs: Update README with Deepseek examples

Adds documentation for using Deepseek's chat API
through the ruby-openai client.
```

### Breaking Change Guidelines

Breaking changes require major version bump (e.g., 8.x → 9.0):

- Changing method signatures
- Removing public methods
- Changing return value structures
- Removing configuration options
- Changing default behaviors

Non-breaking changes (minor/patch):
- Adding new methods
- Adding new parameters (with defaults)
- Fixing bugs
- Improving error messages
- Internal refactoring

### Documentation Updates

Always update when:
- Adding new features → README, CHANGELOG
- Fixing bugs → CHANGELOG
- Changing APIs → README, CHANGELOG
- Deprecating features → README, CHANGELOG with migration guide

### Version Bumping Strategy

- **Patch (8.1.0 → 8.1.1):** Bug fixes, no API changes
- **Minor (8.1.0 → 8.2.0):** New features, backward compatible
- **Major (8.1.0 → 9.0.0):** Breaking changes

## Advanced Topics

### Multi-Client Architecture

Each client is independent:

```ruby
# Different clients for different organizations
client1 = OpenAI::Client.new(
  access_token: "org1_token",
  organization_id: "org-1"
)

client2 = OpenAI::Client.new(
  access_token: "org2_token",
  organization_id: "org-2"
)

# Each maintains separate config
client1.organization_id # => "org-1"
client2.organization_id # => "org-2"
```

### Admin Token Switching

```ruby
client = OpenAI::Client.new(
  access_token: "regular_token",
  admin_token: "admin_token"
)

# Regular endpoints use access_token
client.chat(...)

# Admin endpoints use admin_token automatically
client.usage.costs(...) # Uses admin_token
```

### Beta API Headers

```ruby
client = OpenAI::Client.new(...)

# Add beta headers for specific APIs
beta_client = client.beta(assistants: "v2")

# Headers include: "OpenAI-Beta: assistants=v2"
beta_client.assistants.list
```

### Custom Middleware

```ruby
client = OpenAI::Client.new do |f|
  # Add custom Faraday middleware
  f.response :logger, Logger.new($stdout), bodies: true
  f.request :retry, max: 3
end
```

### Event Stream Parsing

Streaming uses `EventStreamParser` gem:

```ruby
# In lib/openai/http.rb
def to_json_stream(user_proc:)
  parser = EventStreamParser::Parser.new

  proc do |chunk, _bytes, env|
    parser.feed(chunk) do |_type, data|
      user_proc.call(JSON.parse(data)) unless data == "[DONE]"
    end
  end
end
```

## Debugging Tips

### Enable Verbose Logging

```ruby
require "logger"

client = OpenAI::Client.new do |f|
  f.response :logger, Logger.new($stdout), bodies: true
end

# Shows full request/response details
```

### Inspect Client Configuration

```ruby
client = OpenAI::Client.new(...)

# See what config is being used (tokens redacted)
puts client.inspect

# Check specific config
puts client.uri_base
puts client.api_version
puts client.request_timeout
```

### Test Without VCR

```ruby
# In spec
it "calls API directly", :no_vcr do
  # Set OPENAI_ACCESS_TOKEN environment variable
  response = OpenAI::Client.new.chat(...)
  expect(response).to ...
end
```

### Check Token Usage

```ruby
# Rough estimate
content = "Your prompt text here"
token_count = OpenAI.rough_token_count(content)

# For accurate count, use tiktoken_ruby gem (separate)
```

## Resources

### Internal Documentation

- **README.md** - User guide with examples
- **CHANGELOG.md** - Version history
- **CONTRIBUTING.md** - Contribution guidelines
- **CODE_OF_CONDUCT.md** - Community standards
- **UPDATES.md** - Project status report (generated)
- **CLAUDE.md** - This file

### External Resources

- [OpenAI API Documentation](https://platform.openai.com/docs)
- [Ruby Style Guide](https://rubystyle.guide/)
- [RSpec Best Practices](https://rspec.info/documentation/)
- [VCR Documentation](https://github.com/vcr/vcr)
- [Faraday Documentation](https://lostisland.github.io/faraday/)

### Community

- **GitHub Issues:** https://github.com/alexrudall/ruby-openai/issues
- **Pull Requests:** https://github.com/alexrudall/ruby-openai/pulls
- **Discord:** [Ruby AI Builders](https://discord.gg/k4Uc224xVD)
- **Newsletter:** [RailsAI Newsletter](https://mailchi.mp/8c7b574726a9/ruby-openai)

## Checklist for AI Assistants

When working on this codebase, ensure you:

- [ ] Read README.md to understand user-facing features
- [ ] Review CHANGELOG.md for recent changes
- [ ] Check if OPENAI_ACCESS_TOKEN is set (affects VCR behavior)
- [ ] Run tests with `bundle exec rspec` before submitting changes
- [ ] Run linter with `bundle exec rubocop` and fix violations
- [ ] Update README.md if adding user-facing features
- [ ] Update CHANGELOG.md with your changes
- [ ] Use VCR cassettes for all API interactions in tests
- [ ] Follow Ruby and RuboCop style conventions
- [ ] Redact sensitive data (tokens, organization IDs)
- [ ] Consider backward compatibility (breaking changes need major version)
- [ ] Add examples to README for new features
- [ ] Test streaming and non-streaming paths separately
- [ ] Clean up resources (assistants, threads, files) after tests
- [ ] Handle edge cases (empty responses, errors, Unicode)
- [ ] Document any quirks or gotchas

## Conclusion

ruby-openai is a well-architected, thoroughly tested Ruby gem with clear conventions and excellent documentation. The codebase is maintainable, extensible, and follows Ruby best practices.

When contributing:
1. **Understand the architecture** - Client delegates to HTTP module, which uses Faraday
2. **Follow conventions** - Keyword args, snake_case, RuboCop compliance
3. **Test thoroughly** - VCR cassettes, error cases, streaming
4. **Document changes** - README, CHANGELOG, inline comments where helpful
5. **Respect backward compatibility** - Breaking changes only in major versions

The project welcomes contributions from both humans and AI assistants. Follow the guidelines in this document and CONTRIBUTING.md, and your changes will integrate smoothly.

Happy coding! 🤖❤️

---

*This guide was created for ruby-openai v8.1.0 on November 17, 2025*
