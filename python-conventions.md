


##  🐍 Overview

> This document establishes Python AI coding standards and conventions for object-oriented application development, external API integration, provider encapsulation, argument validation, documentation, and structured exception handling.


- Explicit object-oriented architecture.
- Consistent source-code formatting.
- Comprehensive type annotations.
- Predictable instance-state management.
- Centralized argument validation.
- Structured exception handling.
- Maintainable provider interfaces.
- Documentation compatible with MkDocs and mkdocstrings.

## Python Coding Rules of Engagement

1. **End-to-end section anchoring (no partial reconstructions)**
   - You will consider the source files as your starting points. Use them as a baseline.
   - You will treat any pasted snippet as *non-authoritative* unless explicitly told that it is complete.
   - For repairs, you will ground outputs in the **full section** as it exists in the attached source file(s), including any trailing blocks (e.g., right-column logic after expanders).

2. **UI/structure preservation lock**
   Unless a UI change is explicitly requested, you will preserve **layout structure exactly**:

   * columns and their proportions
   * expanders (titles, order, expanded state)
   * control placement (buttons, save blocks, captions/metrics)
   * sequencing of blocks within the tab

3. **Functionality preservation checklist (mandatory in responses)**
   For any “drop-in,” you will generate it in a single, completely fenced-in an editor in the chat, verify it works and include a short **audit checklist** that confirms:

   * no missing variables or inputs required for execution. 
   * preserve legacy variables and all functionality that exists
   * no blocks omitted 
   * all referenced variables/functions exist (or are provided in the drop-in)
   * all imports are present
   * all session-state keys are written before read
   * no upstream state is unintentionally cleared or overwritten

4. **Explicit contract mapping before edits**
   Before changing behavior, you inventory all current functionality and will map:

   * what the tab consumes from `st.session_state`
   * what it produces
   * what other tabs consume from those outputs. his prevents accidental key overloading (e.g., `chunked_documents` reused for embeddings).

5. **Code conventions**
   * Use google-style, docstring documentation comments on all generated members/functionality that are suitable for the generation of documentation with mkdocs (see example): Purpose, Arg, and Return types. 
   * Include type hints on all input parameters.
   * Dataframes should be named like 'df_*'
   * Do not use commentary explaining the obvious in the comments you generate.
   * Disabmbiguate different sections of code with comments.
   * Classes wrapping API functionality that have data members corresponding to the arguments passed to its methods will be guard-checked if they are mandatory and should assigned to the class member (eg. self.member = arg) prior to being used.   
   * Use spaces inside the parentheses, braces, etc. for method definitions, function calls, lists, tuples, and arrays.
   * Do not chop argument/parameter lists, array definitions, or arrays; use line-breaks at 100 characters.


## 🏛️ Class Definition Example

 - The following example demonstrates the preferred class architecture, inheritance model, data-member declarations, constructor initialization, properties, argument validation, and exception-handling conventions.

```python
class Gemini( ):
	"""Shared configuration state for Gemini provider wrappers.

	Purpose:
		Initializes the API credentials, model parameters, generation settings, response
		configuration, and tool selections shared by the specialized Gemini wrapper classes.
		The base class performs no provider requests and contains no workflow-specific processing.

	Attributes:
		google_api_key (Optional[str]): Google API key loaded from application configuration.
		gemini_api_key (Optional[str]): Gemini API key loaded from application configuration.
		model (Optional[str]): Active Gemini model identifier.
		api_version (Optional[str]): API version selected by a specialized wrapper.
		temperature (Optional[float]): Sampling temperature.
		top_p (Optional[float]): Top-p sampling value.
		top_k (Optional[int]): Top-k sampling value.
		candidate_count (Optional[int]): Requested candidate count.
		frequency_penalty (Optional[float]): Frequency-penalty value.
		presence_penalty (Optional[float]): Presence-penalty value.
		max_tokens (Optional[int]): Maximum output-token count.
		instructions (Optional[str]): System instruction text.
		prompt (Optional[str]): Active user prompt.
		response_format (Optional[str]): Requested response format.
		number (Optional[int]): Requested number of generated results.
		response_modalities (List[str]): Requested response modalities.
		stops (List[str]): Stop sequences.
		domains (List[str]): Domain restrictions used by supported search workflows.
		tools (List[str]): Selected provider tools.
		tool_choice (Optional[str]): Tool-selection behavior.
		content_response (Optional[GenerateContentResponse]): Latest content response.
		image_response (Optional[GenerateImagesResponse]): Latest image-generation response.
		content_config (Optional[GenerateContentConfig]): Content-generation configuration.
		function_config (Optional[FunctionCallingConfig]): Function-calling configuration.
		thought_config (Optional[ThinkingConfig]): Thinking configuration.
		genimg_config (Optional[GenerateImagesConfig]): Image-generation configuration.
		image_config (Optional[ImageConfig]): Image-output configuration.
		tool_config (Optional[List[types.Tool]]): Provider tool configuration.
	"""

	google_api_key: Optional[ str ]
	gemini_api_key: Optional[ str ]
	model: Optional[ str ]
	api_version: Optional[ str ]
	temperature: Optional[ float ]
	top_p: Optional[ float ]
	top_k: Optional[ int ]
	candidate_count: Optional[ int ]
	frequency_penalty: Optional[ float ]
	presence_penalty: Optional[ float ]
	max_tokens: Optional[ int ]
	instructions: Optional[ str ]
	prompt: Optional[ str ]
	response_format: Optional[ str ]
	number: Optional[ int ]
	response_modalities: List[ str ]
	stops: List[ str ]
	domains: List[ str ]
	tools: List[ str ]
	tool_choice: Optional[ str ]
	content_response: Optional[ GenerateContentResponse ]
	image_response: Optional[ GenerateImagesResponse ]
	content_config: Optional[ GenerateContentConfig ]
	function_config: Optional[ FunctionCallingConfig ]
	thought_config: Optional[ ThinkingConfig ]
	genimg_config: Optional[ GenerateImagesConfig ]
	image_config: Optional[ ImageConfig ]
	tool_config: Optional[ List[ types.Tool ] ]

	def __init__( self ) -> None:
		"""Initialize shared Gemini wrapper state.

		Purpose:
			Initializes common credentials, model parameters, request configuration, tool
			selections, and response placeholders used by the specialized Gemini wrappers.
			The constructor performs local state assignment only.

		Returns:
			None: This method initializes object state through side effects.
		"""
		self.google_api_key = cfg.GOOGLE_API_KEY
		self.gemini_api_key = cfg.GEMINI_API_KEY
		self.model = None
		self.api_version = None
		self.temperature = None
		self.top_p = None
		self.top_k = None
		self.candidate_count = None
		self.frequency_penalty = None
		self.presence_penalty = None
		self.max_tokens = None
		self.instructions = None
		self.prompt = None
		self.response_format = None
		self.number = None
		self.response_modalities = [ ]
		self.stops = [ ]
		self.domains = [ ]
		self.tools = [ ]
		self.tool_choice = None
		self.content_response = None
		self.image_response = None
		self.content_config = None
		self.function_config = None
		self.thought_config = None
		self.genimg_config = None
		self.image_config = None
		self.tool_config = None


class Chat( Gemini ):
	"""Gemini text-generation wrapper.

	Purpose:
		Executes text-generation, grounding, structured-output, streaming, URL Context,
		File Search, Google Search, Google Maps, and Code Execution workflows through the
		Gemini Interactions API. The class preserves the application-facing contract used by
		Jeni while maintaining conversation history through the existing client-managed
		application state.

	Attributes:
		use_vertex (bool): Whether Vertex AI configuration is enabled.
		http_options (HttpOptions): Gemini client HTTP configuration.
		client (Optional[genai.Client]): Gemini SDK client.
		storage_client (Optional[storage.Client]): Optional Google Cloud Storage client.
		contents (Optional[List[Dict[str, Any]]]): Complete Interactions input timeline.
		input_steps (List[Dict[str, Any]]): Interactions input steps submitted to Gemini.
		image_uri (Optional[str]): Optional image URI retained for interface compatibility.
		audio_uri (Optional[str]): Optional audio URI retained for interface compatibility.
		file_path (Optional[str]): Optional local file path retained for compatibility.
		files (List[str]): File identifiers retained for interface compatibility.
		content_block (str): Additional content prepended to the active prompt.
		context (List[Dict[str, Any]]): Existing application-managed conversation history.
		urls (List[str]): URL-context values.
		max_urls (int): Maximum URL values included in the prompt.
		response_schema (Optional[Dict[str, Any]]): Parsed structured-output schema.
		safety_profile (str): Safety-profile value retained for UI compatibility.
		safety_settings (Optional[List[SafetySetting]]): Optional Gemini safety settings.
		file_search_store_names (List[str]): File Search Store resource names.
		interaction (Optional[Any]): Most recent Gemini Interaction.
		interaction_id (Optional[str]): Identifier of the most recent Interaction.
		steps (List[Any]): Steps returned by the most recent Interaction.
		response (Optional[Any]): Raw response used by application token accounting.
		output_text (str): Generated response text.
		grounding_sources (List[Dict[str, Any]]): Normalized grounding citations.
		generation_config (Dict[str, Any]): Interactions generation configuration.
		interaction_response_format (Optional[Any]): Interactions response-format value.
		tool_objects (List[Dict[str, Any]]): Interactions server-side tool definitions.
		stream (bool): Whether streaming is enabled.
		stream_handler (Optional[Callable[[str], None]]): Text-delta callback.
	"""

	use_vertex: bool
	http_options: HttpOptions
	client: Optional[ genai.Client ]
	storage_client: Optional[ storage.Client ]
	contents: Optional[ List[ Dict[ str, Any ] ] ]
	input_steps: List[ Dict[ str, Any ] ]
	image_uri: Optional[ str ]
	audio_uri: Optional[ str ]
	file_path: Optional[ str ]
	files: List[ str ]
	content_block: str
	context: List[ Dict[ str, Any ] ]
	urls: List[ str ]
	max_urls: int
	response_schema: Optional[ Dict[ str, Any ] ]
	safety_profile: str
	safety_settings: Optional[ List[ SafetySetting ] ]
	file_search_store_names: List[ str ]
	interaction: Optional[ Any ]
	interaction_id: Optional[ str ]
	steps: List[ Any ]
	response: Optional[ Any ]
	output_text: str
	grounding_sources: List[ Dict[ str, Any ] ]
	generation_config: Dict[ str, Any ]
	interaction_response_format: Optional[ Any ]
	tool_objects: List[ Dict[ str, Any ] ]
	stream: bool
	stream_handler: Optional[ Callable[ [ str ], None ] ]

	def __init__( self, model: str = 'gemini-2.5-flash-lite' ) -> None:
		"""Initialize the Chat wrapper.

		Purpose:
			Initializes text-generation configuration, Interactions request state, grounding
			state, conversation-history state, and response placeholders. The constructor
			performs local state assignment only.

		Args:
			model (str): Default Gemini text-generation model.

		Returns:
			None: This method initializes object state through side effects.
		"""
		super( ).__init__( )
		self.gemini_api_key = cfg.GEMINI_API_KEY
		self.google_api_key = cfg.GOOGLE_API_KEY
		self.api_version = 'v1beta'
		self.http_options = types.HttpOptions( api_version=self.api_version )
		self.use_vertex = False
		self.client = None
		self.storage_client = None
		self.model = model
		self.prompt = None
		self.instructions = None
		self.number = 1
		self.candidate_count = 1
		self.temperature = 0.0
		self.top_p = 0.0
		self.top_k = 0
		self.frequency_penalty = 0.0
		self.presence_penalty = 0.0
		self.max_tokens = 0
		self.stops = [ ]
		self.response_format = None
		self.response_schema = None
		self.response_modalities = [ ]
		self.media_resolution = None
		self.tool_choice = None
		self.tools = [ ]
		self.tool_objects = [ ]
		self.generation_config = { }
		self.interaction_response_format = None
		self.safety_profile = ''
		self.safety_settings = None
		self.contents = None
		self.input_steps = [ ]
		self.content_block = ''
		self.context = [ ]
		self.urls = [ ]
		self.max_urls = 0
		self.files = [ ]
		self.file_search_store_names = [ ]
		self.image_uri = None
		self.audio_uri = None
		self.file_path = None
		self.interaction = None
		self.interaction_id = None
		self.steps = [ ]
		self.response = None
		self.content_response = None
		self.output_text = ''
		self.grounding_metadata = None
		self.grounding_sources = [ ]
		self.stream = False
		self.stream_handler = None

	@property
	def model_options( self ) -> List[ str ]:
		"""Return supported Gemini text-generation models.

		Purpose:
			Provides the text-generation model identifiers exposed by the Jeni Text,
			Document Q&A, File Search Stores, and Google Cloud Buckets interfaces.

		Returns:
			List[str]: Supported Gemini text-generation model identifiers.
		"""
		return [ 'gemini-2.5-flash', 'gemini-2.5-flash-lite', 'gemini-2.5-pro',
			'gemini-3.1-flash-lite', 'gemini-3.1-pro-preview', 'gemini-3.5-flash',
			'gemini-3.6-flash', ]

	def get_supported_tools( self, model: str ) -> List[ str ]:
		"""Return tools supported by the selected model.

		Purpose:
			Builds the tool list consumed by the Jeni Text controls and conditionally includes
			Google Maps for models that expose that capability.

		Args:
			model (str): Gemini model identifier.

		Returns:
			List[str]: Tool identifiers supported by the selected model.

		Raises:
			Error: Raised when validation or tool-list construction fails.
			ValueError: Raised when ``model`` is missing.
		"""
		try:
			throw_if( 'model', model )
			self.model = model
			self.options = [ 'google_search', 'url_context', 'file_search', 'code_execution', ]

			if self.supports_google_maps( self.model ):
				self.options.append( 'google_maps' )

			return self.options
		except Exception as e:
			exception = Error( e )
			exception.module = 'gemini'
			exception.cause = 'Chat'
			exception.method = 'get_supported_tools( self, model: str ) -> List[ str ]'
			Logger( ).write( exception )
			raise exception
```

## Source-file organization 

- Begin each module with a comprehensive file header.
- Include assembly name, filename, author, creation date, and modification information.
- Include copyright, licensing, and author contact information.
- Include a module-level summary describing its responsibilities.
- Use from __future__ import annotations before other imports.
- Declare dependencies at the module level.
- Use relative imports for internal package dependencies.
- Import application configuration using the alias cfg.
- Centralize shared utility functions before class definitions.
- Define base classes before their derived classes.
- Group related provider functionality into the same module.
- Centralize exception and logging functionality in boogr.py.


## 📁 Source-File Organization

> Source files shall maintain a consistent organizational structure that clearly identifies module responsibilities, dependencies, shared functionality, and class relationships.

- Begin each module with a comprehensive file header.
- Include the assembly name, filename, author, creation date, and modification information.
- Include copyright, licensing, and author contact information.
- Include a module-level summary describing its responsibilities.
- Use `from __future__ import annotations` before other imports.
- Declare dependencies at the module level.
- Use relative imports for internal package dependencies.
- Import application configuration using the alias `cfg`.
- Centralize shared utility functions before class definitions.
- Define base classes before their derived classes.
- Group related provider functionality into the same module.
- Centralize exception and logging functionality in `boogr.py`.

### 📑 Preferred Module Structure

| Order | Section |
| :---: | :--- |
| 1 | Module header, copyright, and licensing information |
| 2 | Module-level documentation |
| 3 | Future imports |
| 4 | External dependencies |
| 5 | Internal package dependencies |
| 6 | Shared utility functions |
| 7 | Base-class definitions |
| 8 | Derived-class definitions |

---

## 🎨 Formatting and Whitespace

> Source code shall follow the established project-specific formatting conventions to maintain visual consistency, readability, and structural clarity.

| No. | Convention | Example |
| :---: | :--- | :--- |
| 1 | Use tabs for indentation. | One tab per scope |
| 2 | Insert whitespace inside function-call parentheses. | `len( values )` |
| 3 | Insert whitespace inside method-declaration parentheses. | `def fetch( self, url: str )` |
| 4 | Insert whitespace inside empty parentheses. | `Logger( )` |
| 5 | Insert whitespace inside collection brackets. | `[ 'a', 'b' ]` |
| 6 | Insert whitespace inside dictionary braces. | `{ 'name': value }` |
| 7 | Insert whitespace inside subscript brackets. | `self.headers[ 'Accept' ]` |
| 8 | Insert whitespace inside generic type brackets. | `List[ str ]` |
| 9 | Represent empty lists using spaced brackets. | `[ ]` |
| 10 | Represent empty dictionaries using spaced braces. | `{ }` |
| 11 | Include spaces around assignment operators. | `self.timeout = time` |
| 12 | Include spaces around comparison and arithmetic operators. | `self.timeout > 0` |
| 13 | Include whitespace after type-annotation colons. | `timeout: int` |
| 14 | Generally omit spaces around parameter-default assignments. | `time: int=10` |
| 15 | Prefer single-quoted string literals. | `'fetchers'` |
| 16 | Use triple-double-quoted class and method docstrings. | `"""Documentation."""` |
| 17 | Use blank lines to separate logical processing blocks. | Validation, processing, return |
| 18 | Wrap lengthy expressions and signatures across continuation lines. | Multi-parameter API calls |
| 19 | Include explicit parentheses in base-class declarations. | `class Fetcher( ):` |



## 🏷️ Naming Conventions

> Identifiers shall use descriptive and consistent naming conventions that communicate their purpose, scope, and operational responsibilities.

| No. | Convention | Example |
| :---: | :--- | :--- |
| 1 | Use PascalCase for class names. | `WebFetcher` |
| 2 | Preserve recognizable provider names and acronyms. | `USGSWaterData` |
| 3 | Use snake_case for method names. | `extract_structured_data` |
| 4 | Use snake_case for function names. | `encode_image` |
| 5 | Use snake_case for data members. | `self.api_key` |
| 6 | Use snake_case for parameters. | `max_documents` |
| 7 | Use snake_case for local variables. | `current_url` |
| 8 | Use uppercase snake_case for configuration constants. | `cfg.NASA_API_KEY` |
| 9 | Avoid leading underscores in ordinary method names. | `create_schema` |
| 10 | Use descriptive verb-based method names. | `validate_destination` |
| 11 | Use noun-based names for stored data and properties. | `self.documents` |
| 12 | Use descriptive prefixes for Boolean flags. | `use_playwright`, `include_metadata` |
| 13 | Use the `_options` suffix for properties exposing supported values. | `mode_options` |
| 14 | Use the `active_` prefix to distinguish effective request settings from defaults. | `active_max_documents` |
| 15 | Use consistent names for common provider operations. | `fetch`, `request`, `create_schema` |
| 16 | Use conventional aliases for common libraries. | `pd`, `np`, `dt`, `plt` |



## 🏗️ Class Architecture and Organization

> Classes shall employ object-oriented design principles that promote encapsulation, inheritance, predictable state management, and separation of responsibilities.

### 🧩 Architectural Conventions

- Favor object-oriented encapsulation over collections of unrelated functions.
- Define a shared base class for common provider configuration and behavior.
- Derive specialized provider classes from an appropriate base class.
- Encapsulate each external service within a dedicated provider class.
- Declare typed data members at the beginning of each class.
- Separate member declarations from instance initialization.
- Initialize instance state through `__init__`.
- Invoke the parent constructor using `super( ).__init__( )`.
- Keep constructors primarily responsible for configuration and initialization.
- Generally defer external provider requests until an operational method is invoked.
- Use public instance members for request parameters, configuration, and results.
- Implement `__dir__` to explicitly identify publicly exposed members.
- Expose supported provider values using `@property`.
- Keep properties simple and predominantly read-only.
- Define common operational interfaces in base classes.
- Use `NotImplementedError` for operations requiring subclass implementation.
- Maintain provider-specific behavior within derived classes.

### 📐 Preferred Class-Member Ordering

| Order | Member Category | Purpose |
| :---: | :--- | :--- |
| 1 | Class declaration | Defines the class and its inheritance relationships. |
| 2 | Class docstring | Documents class responsibilities and attributes. |
| 3 | Typed data-member declarations | Defines instance-member names and types. |
| 4 | Constructor (`__init__`) | Initializes configuration and instance state. |
| 5 | Introspection (`__dir__`) | Identifies publicly exposed members. |
| 6 | Properties (`@property`) | Exposes supported values and derived information. |
| 7 | Operational methods | Implements application and provider functionality. |



## 🔤 Type Annotations and Declarations

>  Type annotations shall be used throughout the codebase to establish explicit method contracts, improve static analysis, and document supported input and output types.

| No. | Convention | Example |
| :---: | :--- | :--- |
| 1 | Provide type annotations for all method parameters. | `url: str` |
| 2 | Provide explicit return-type annotations for every method. | `-> Result` |
| 3 | Provide explicit return types for constructors. | `-> None` |
| 4 | Declare data-member types before the constructor. | `timeout: int` |
| 5 | Use `Optional` for nullable member declarations. | `Optional[ str ]` |
| 6 | Use union types where multiple return types are possible. | `Result \| None` |
| 7 | Specify collection element types. | `List[ Document ]` |
| 8 | Specify dictionary key and value types. | `Dict[ str, Any ]` |
| 9 | Use nested generic types for structured data. | `List[ Dict[ str, Any ] ]` |
| 10 | Use actual SDK types where available. | `Optional[ Response ]` |
| 11 | Use `Any` for genuinely heterogeneous data. | `payload: Any` |
| 12 | Use `object` for unrestricted validation inputs. | `value: object` |
| 13 | Define parameters explicitly rather than using variadic arguments. | No `*args` or `**kwargs` definitions |
| 14 | Use meaningful default parameter values where applicable. | `results: int=10` |
| 15 | Use `None` when omission has distinct semantic meaning. | Inherit constructor configuration |
| 16 | Do not use mutable collections as default parameter values. | Initialize collections within the method or constructor. |



## 📚 Documentation Conventions

>  All source-code documentation shall follow a consistent Google-style docstring format, extended to include an explicit `Purpose:` section and suitable for automated documentation generation using MkDocs and mkdocstrings.

### 📝 General Documentation Requirements

- Document every class, constructor, function, property, and method.
- Use Google-style docstrings with a customized `Purpose:` section.
- Begin each docstring with a concise summary.
- Separate documentation sections with blank lines.
- Include a `Purpose:` section describing operational responsibilities.
- Include an `Attributes:` section in class documentation.
- Document data-member names, types, and responsibilities.
- Include an `Args:` section for applicable method parameters.
- Document parameter constraints and default behavior.
- Include a `Returns:` section, including for constructors.
- Include a `Raises:` section where relevant.
- Document method side effects and retained instance state.
- Document provider-specific behavior and limitations.
- Maintain documentation suitable for automated API documentation generation.
- Use reStructuredText-style inline literals where appropriate.
- Use comments to clarify implementation details rather than restate obvious statements.

### 📋 Documentation Sections

| Section | Purpose |
| :--- | :--- |
| Summary | Provides a concise description of the documented member. |
| `Purpose:` | Describes operational responsibilities and behavior. |
| `Attributes:` | Documents class data members, types, and responsibilities. |
| `Args:` | Documents method arguments, types, defaults, and constraints. |
| `Returns:` | Identifies the returned type and describes the returned value. |
| `Raises:` | Identifies relevant exceptions and their triggering conditions. |

### 🏛️ Class Documentation Template

```python
"""Concise class description.

Purpose:
	Describes the responsibilities of the class, its operational
	context, and its interaction with external providers.

Attributes:
	member (type): Description of the member.
	member (type): Description of the member.
"""
```

### 🔧 Method Documentation Template

```python
"""Concise method description.

Purpose:
	Describes the operation, its responsibilities, and any
	relevant processing or state-management behavior.

Args:
	argument (type): Description of the argument and its constraints.

Returns:
	type: Description of the returned value.

Raises:
	Error: Description of the failure condition.
"""
```

 

## 🛡️ Argument Validation

>  Argument validation shall employ centralized guard clauses that prevent invalid values from entering provider operations, request construction, and subsequent processing workflows.

### ✅ Validation Conventions

- Centralize required argument validation using `throw_if`.
- Validate mandatory arguments before performing provider operations.
- Pass the argument name and value to the validation function.
- Reject `None` for required arguments.
- Reject empty and whitespace-only strings for required arguments.
- Reject empty lists, tuples, dictionaries, and sets for required arguments.
- Recognize numeric zero as a potentially valid argument.
- Recognize Boolean `False` as a potentially valid argument.
- Use descriptive exception messages identifying invalid arguments.
- Enforce provider-specific numeric ranges.
- Validate enumerated values against supported options.
- Validate identifiers, URLs, and provider-specific formats where necessary.
- Raise exceptions for invalid values instead of proceeding with invalid request state.
- Place argument guards inside the method's exception-handling block.
- Generally exempt constructors and simple properties from operational guard clauses.

### 🔍 Required Argument Validation Example

```python
throw_if( 'model', model )
self.model = model
```

>  The argument is validated before it is assigned to the corresponding instance member or used in an operational workflow.

### 📊 Validation Behavior

| Argument Value | Expected Behavior |
| :--- | :--- |
| `None` | Reject when the argument is required. |
| `''` | Reject when nonempty text is required. |
| Whitespace-only string | Reject when nonblank text is required. |
| `[ ]` | Reject when a nonempty collection is required. |
| `{ }` | Reject when a nonempty mapping is required. |
| Empty tuple | Reject when a nonempty collection is required. |
| Empty set | Reject when a nonempty collection is required. |
| `0` | Accept when permitted by the argument contract. |
| `0.0` | Accept when permitted by the argument contract. |
| `False` | Accept when permitted by the argument contract. |
| Out-of-range numeric value | Reject when outside the supported range. |
| Unsupported enumerated value | Reject when outside the supported options. |
| Valid argument | Continue processing. |

 
## 🚨 Exception-Handling Conventions

> Exception handling shall employ a consistent, structured pattern that captures operational failures, identifies their origin, records relevant error information, and propagates failures to the calling application.

### ⚙️ General Exception-Handling Requirements

- Encapsulate operational method bodies within `try-except` blocks.
- Catch operational exceptions using `except Exception`.
- Convert native exceptions into the application's custom `Error` type.
- Populate the exception's `module` member.
- Populate the exception's `cause` member with the originating class or function.
- Populate the exception's `method` member with the originating method signature.
- Use the centralized `Logger` class to record exceptions where implemented.
- Propagate exceptions to the calling application.
- Preserve existing `Error` exceptions where explicitly handled.
- Use `raise exception from None` where native exception chaining is intentionally suppressed.
- Use `finally` blocks where external resources require guaranteed cleanup.
- Avoid unnecessary exception handling in simple constructors and properties.
- Use descriptive error messages rather than unexplained error codes.

### 🧾 Exception Metadata

| Member | Responsibility |
| :--- | :--- |
| `exception.module` | Identifies the originating Python module. |
| `exception.cause` | Identifies the originating class or function. |
| `exception.method` | Identifies the originating method signature. |
| `Logger( ).write( exception )` | Records the structured exception. |
| `raise exception` | Propagates the exception to the caller. |

### 🔧 Established Exception-Handling Pattern

```python
except Exception as e:
	exception = Error( e )
	exception.module = 'gemini'
	exception.cause = 'Chat'
	exception.method = 'get_supported_tools( self, model: str ) -> List[ str ]'
	Logger( ).write( exception )
	raise exception
```



## 🏁 Summary

> The preceding coding conventions establish a consistent Python development standard centered on explicit object-oriented architecture, comprehensive documentation, predictable method contracts, centralized validation, and structured exception handling.

| Category | Established Standard |
| :--- | :--- |
| 📁 Source organization | Structured modules with documented responsibilities |
| 🎨 Formatting | Consistent project-specific whitespace and indentation |
| 🏷️ Naming | Descriptive PascalCase and snake_case identifiers |
| 🏗️ Architecture | Object-oriented provider encapsulation |
| 🔤 Type annotations | Explicit parameter, member, and return types |
| 📚 Documentation | Extended Google-style docstrings |
| 🛡️ Validation | Centralized guard-clause validation |
| 🚨 Exception handling | Structured custom exceptions and centralized logging |
| ⚙️ Configuration | Centralized application and provider configuration |
| 🔄 State management | Explicit instance-member initialization and retention |

>  These conventions shall serve as the baseline for maintaining consistent, readable, inspectable, and maintainable Python source code across application modules and provider integrations.
