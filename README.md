# @opentui/core with patched-in Deno support

## How to use?

1. Clone this repo into a subdirectory witin your Deno project or clone this repo as a git submodule

2. add a link into the root deno.json to override the official @opentui/core (ensure that you have first installed the official package via Deno install and then run `deno clean`)
```json
{
  "links": ["[path-to-this-cloned-repo]/@opentui/core"]
}
```

3. run `deno install` to complete the patch
