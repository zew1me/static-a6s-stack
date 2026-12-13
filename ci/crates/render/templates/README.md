<!-- Generated file. Edit data/tools/ for tool entries or ci/crates/render/templates/README.md for page text. -->

# Static Analysis Stack

This is my fork of [Static Analysis Tools](https://github.com/analysis-tools-dev/static-analysis). It highlights my preferred static analysis tools for the languages I know and use, then keeps the full upstream catalog available for reference.

{% if !stack.is_empty() %}## Preferred stack

These are fork-specific picks, not upstream recommendations. All tools also appear in the full catalog below.

### Repository workflow

- **Run project commands with the existing package manager** when it already handles the runtime or scripts (for example, uv, npm, pnpm, or Bun). Use [Mix](https://mix.hexdocs.pm/Mix.html) for Elixir dependencies and project tasks. For shared tasks that don’t fit there, prefer [Task](https://taskfile.dev/) (`Taskfile.yml`) or [Just](https://just.systems/) (`Justfile`). Keep an existing `Makefile` if it works; don’t introduce one for a new setup.
- **Use deeper source analysis only for a concrete need.** Consider Semgrep or CodeQL when you need source or data-flow checks that your language tools and ast-grep rules don’t cover. Neither is a default check.

{% if !stack.recommended.is_empty() %}### Recommended

{% call stack_list(stack.recommended) %}{% endcall %}
{% endif %}{% if !stack.type_checkers.is_empty() %}### Type checking: choose one per language

Pick the checker that fits your project’s typing rules, framework support, and editor workflow. You don’t need to run all of them.

{% for (language, checkers) in stack.type_checkers %}#### {{ language }}

{% call stack_list(checkers) %}{% endcall %}
{% endfor %}
{% endif %}{% include "framework-library-addons.md" %}

{% if !stack.not_recommended.is_empty() %}### Not recommended for new projects

These aren’t defaults for this stack. They may still be maintained or useful in existing projects.

{% call stack_list(stack.not_recommended) %}{% endcall %}
{% endif %}{% if !stack.evaluate.is_empty() %}### Modern tools to evaluate

Promising options for specific needs, not part of the recommended stack.

{% call stack_list(stack.evaluate) %}{% endcall %}
{% endif %}{% endif %}## Full catalog

The catalog covers linters, formatters, and other static analysis tools. See the [upstream website](https://analysis-tools.dev/) for rankings, comments, and additional resources.

### Meaning of symbols

- :copyright: stands for proprietary software. All other tools are open source.
- :information_source: indicates that the community does not recommend the tool for new projects. The icon links to the discussion issue.
- :warning: means that the tool was not updated for more than one year, or its repository was archived.

See the [contribution criteria](CONTRIBUTING.md) before proposing a new catalog entry. For changes to this fork’s preferred stack, see [how to mark a stack pick](CONTRIBUTING.md#preferred-stack-fork-only).

Also check out the sister project, [awesome-dynamic-analysis](https://github.com/mre/awesome-dynamic-analysis).

### Table of Contents

#### [Programming Languages](#programming-languages-1)

| | | |
|---|---|---|
{%- for row in self.linter_rows() %}
|{% for (language, _) in row %} [{{ language.name }}](#{{ language.value }}) |{% endfor %}
{%- endfor %}

#### [Multiple Languages](#multiple-languages-1)

#### [Other](#other-1)
<details>
 <summary>Show Other</summary>

| | | |
|---|---|---|
{%- for row in self.other_rows() %}
|{% for (tag, _) in row %} [{{ tag.name }}](#{{ tag.value }}) |{% endfor %}
{%- endfor %}

</details>

---

## Programming Languages

{%- for (language, linters) in linters %}

<a id="{{ language.value }}"></a>
<h2>{{ language.name }}</h2>

{% call tool_list(linters) %}{% endcall %}

{%- endfor %}

## Multiple languages

{% call tool_list(multi) %}{% endcall %}

## Other

{% for (tag, others) in others %}

<a id="{{ tag.value }}"></a>
<h2>{{ tag.name }}</h2>

{% call tool_list(others) %}{% endcall %}

{%- endfor %}

## More collections

{% for collection in collections -%}
- [{{ collection.name }}]({{ collection.homepage }}) — {{ collection.description }}
{% endfor %}

## License

[![CC0](https://i.creativecommons.org/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, [Matthias Endler](https://endler.dev) has waived all copyright and related or neighboring rights to this work.
The underlying source code used to format and display that content is licensed under the MIT license.

{% macro tool_list(entries) -%}
{% for tool in entries if !tool.is_deprecated() %}
- [{{ tool.name }}]({{ tool.homepage }}){% if let Some(discussion) = tool.discussion %} [:information_source:](<{{ discussion }}>){% endif %}{% if tool.is_proprietary() %} :copyright:{% endif %} — {{ tool.description }}
{% endfor %}
{% for tool in entries if tool.is_deprecated() %}
{% if loop.first %}
<details>
<summary>Show Deprecated</summary>
{% endif %}
- **{{ tool.name }}**{% if let Some(discussion) = tool.discussion %} [:information_source:](<{{ discussion }}>){% endif %} :warning:{% if tool.is_proprietary() %} :copyright:{% endif %} — {{ tool.description }}
{% if loop.last %}
</details>
{% endif %}
{% endfor %}
{%- endmacro %}

{% macro stack_list(entries) -%}
{% for tool in entries -%}
{% if let Some(pick) = tool.stack -%}
- [{{ tool.name }}]({{ tool.homepage }}){% if tool.is_proprietary() %} :copyright:{% endif %}{% if tool.is_deprecated() %} :warning:{% endif %}{% for role in pick.roles %} `{{ role }}`{% endfor %} — {{ pick.note }}
{% endif -%}
{% endfor -%}
{%- endmacro %}
