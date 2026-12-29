---
title: mesheryctl-design-delete
display_title: false
command: design
subcommand: delete
categories: [mesheryctl-design]
aliases:
- /reference/references/mesheryctl/design/delete/
---

# mesheryctl design delete

Delete design file

## Synopsis

Delete a design by ID, exact name, unique ID prefix, file, or URL.
	A file or URL is removed from the Kubernetes clusters selected with --contexts; deleting a stored design by ID or name contacts no cluster and rejects --contexts.
	When a positional target is passed, it is resolved with the following precedence:
	1. Existing local file path
	2. Remote URL
	3. Design lookup by full ID, exact name, or unique ID prefix. Full IDs are matched case-insensitively and take precedence over names; exact names take precedence over ID prefixes. Name prefixes are not accepted, and duplicate exact names are rejected.
	
<pre class='codeblock-pre'>
<div class='codeblock'>
<div class='clipboardjs'>
mesheryctl design delete [flags]

</div>
</div>
</pre> 

## Examples

delete a design file
<pre class='codeblock-pre'>
<div class='codeblock'>
<div class='clipboardjs'>
mesheryctl design delete [file | URL] --contexts [connection-id]

</div>
</div>
</pre> 

delete a design by ID
<pre class='codeblock-pre'>
<div class='codeblock'>
<div class='clipboardjs'>
mesheryctl design delete [ID]

</div>
</div>
</pre> 

delete a design by its exact name
<pre class='codeblock-pre'>
<div class='codeblock'>
<div class='clipboardjs'>
mesheryctl design delete [design-name]

</div>
</div>
</pre> 

delete a design using --file
<pre class='codeblock-pre'>
<div class='codeblock'>
<div class='clipboardjs'>
mesheryctl design delete -f [file | URL] --contexts [connection-id]

</div>
</div>
</pre> 

delete a design file without an interactive prompt
<pre class='codeblock-pre'>
<div class='codeblock'>
<div class='clipboardjs'>
mesheryctl design delete -f [file | URL] --contexts [connection-id] --yes

</div>
</div>
</pre> 

## Options

<pre class='codeblock-pre'>
<div class='codeblock'>
      --contexts string   Kubernetes clusters to target: comma-separated connection IDs (see 'mesheryctl connection list --kind kubernetes') or Kubernetes context IDs, or 'all' for every cluster connected to this Meshery Server
  -f, --file string       Path to design file
  -h, --help              help for delete
  -y, --yes               (optional) assume yes for user interactive prompts.

</div>
</pre>

## Options inherited from parent commands

<pre class='codeblock-pre'>
<div class='codeblock'>
      --config string   path to config file (default "~/.meshery/config.yaml")
  -t, --token string    Path to token file default from current context
  -v, --verbose         verbose output

</div>
</pre>

## See Also

Go back to [command reference index]({{< ref "reference/mesheryctl/_index.md" >}}), if you want to add content manually to the CLI documentation, please refer to the [instruction]({{< ref "project/contributing/cli/cli.md#documenting" >}}) for guidance.
