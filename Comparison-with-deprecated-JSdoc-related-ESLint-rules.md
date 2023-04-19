ESLint has end-of-lifed their jsdoc support and are recommending eslint-plugin-jsdoc as a replacement: https://eslint.org/blog/2018/11/jsdoc-end-of-life

## JSDoc features deprecated by ESLint

| Deprecated JSDoc component | `eslint-plugin-jsdoc` replacement or tracking issue |
|--|--|
|"Maintaining the [Doctrine](https://github.com/eslint/doctrine) JSDoc comment parser" | ~[jsdoctypeparser](https://github.com/jsdoctypeparser/jsdoctypeparser)~ -> ~[jsdoc-type-pratt-parser](https://github.com/jsdoc-type-pratt-parser/jsdoc-type-pratt-parser)~ (complete)
|"The [require-jsdoc](https://eslint.org/docs/rules/require-jsdoc) rule" | [`require-jsdoc`](https://github.com/gajus/eslint-plugin-jsdoc#eslint-plugin-jsdoc-rules-require-jsdoc) ~[#162](https://github.com/gajus/eslint-plugin-jsdoc/issues/162)~ (complete)
|"The [valid-jsdoc](https://eslint.org/docs/rules/valid-jsdoc) rule" | See tables below; ~[#107](https://github.com/gajus/eslint-plugin-jsdoc/issues/107)~ (complete)
|"The [SourceCode#getJSDocComment](https://eslint.org/docs/developer-guide/working-with-rules#contextgetsourcecode) method" | ~[#189](https://github.com/gajus/eslint-plugin-jsdoc/issues/189) (to overcome its planned removal).~ (complete)

## Equivalents for `valid-jsdoc` features

|Number|Feature from [valid-jsdoc](https://eslint.org/docs/rules/valid-jsdoc#rule-details) rule|Replacement within `eslint-plugin-jsdoc` or tracking issue|Notes
|--|--|--|--|
|1|"missing return tag: `@return` or `@returns`" | [`require-returns`](https://github.com/gajus/eslint-plugin-jsdoc#require-returns)
|2|"missing ... return type" | [`require-returns-type`](https://github.com/gajus/eslint-plugin-jsdoc#require-returns-type)
|3|"missing ... return description" | [`require-returns-description`](https://github.com/gajus/eslint-plugin-jsdoc#require-returns-description)
|4| Requiring `return` statement upon use of `@return(s)` tag | [`require-returns-check`](https://github.com/gajus/eslint-plugin-jsdoc#require-returns-check) | Behavior not in feature summary but was referenced in documentation code comment 
|5|"missing parameter tag: `@arg`, `@argument`, or `@param`" | [`require-param`](https://github.com/gajus/eslint-plugin-jsdoc#eslint-plugin-jsdoc-rules-require-param) |
|6|"missing parameter ... type" | [`require-param-type`](https://github.com/gajus/eslint-plugin-jsdoc#eslint-plugin-jsdoc-rules-require-param-type)
|7|"missing parameter ... description" | [`require-param-description`](https://github.com/gajus/eslint-plugin-jsdoc#eslint-plugin-jsdoc-rules-require-param-description)
|8|"inconsistent order of parameter names in a comment compared to the function or method" | [`check-param-names`](https://github.com/gajus/eslint-plugin-jsdoc#eslint-plugin-jsdoc-rules-check-param-names)
|9|"Duplicate JSDoc parameter"| [`check-param-names`](https://github.com/gajus/eslint-plugin-jsdoc#eslint-plugin-jsdoc-rules-check-param-names) | Behavior not in feature summary nor referenced in documentation code comment, but reported [in source](https://github.com/eslint/eslint/blob/0fb5fd402334098dc44cbfbb8ab25919da04843d/lib/rules/valid-jsdoc.js#L401-L406)
|10|"syntax error" | [`valid-types`](https://github.com/gajus/eslint-plugin-jsdoc#valid-types) | ~We should examine [source](https://github.com/eslint/eslint/blob/0fb5fd402334098dc44cbfbb8ab25919da04843d/lib/rules/valid-jsdoc.js) or [tests](https://github.com/eslint/eslint/blob/caeb223c4f7b0b6fe35e5348ae0df4c6446b5bed/tests/lib/rules/valid-jsdoc.js) to see other implications~ (*Examined and missing subfeatures added*)
|11|"Missing JSDoc for parameter" (where `@param` tag is present, but not a name for it) | [`require-param-name`](https://github.com/gajus/eslint-plugin-jsdoc#eslint-plugin-jsdoc-rules-require-param-name) | Behavior not in feature summary nor referenced in documentation code comment, but reported [in source](https://github.com/eslint/eslint/blob/0fb5fd402334098dc44cbfbb8ab25919da04843d/lib/rules/valid-jsdoc.js#L472-L478)

The "correct" code comments for `valid-jsdoc` also mention some specific behavior pertaining to these features:

|Tag|Behavior|`eslint-plugin-jsdoc` equivalent or tracking issue|
|--|--|--|
`@returns` | "`@constructor` tag allows missing `@returns` tag" (#1 above) | [`require-returns`](https://github.com/gajus/eslint-plugin-jsdoc#require-returns) (since [v4.8.1](https://github.com/gajus/eslint-plugin-jsdoc/releases/tag/v4.8.1))
`@returns` | "class constructor allows missing `@returns` tag" (#1 above) | [`require-returns`](https://github.com/gajus/eslint-plugin-jsdoc#require-returns) (since [v4.8.1](https://github.com/gajus/eslint-plugin-jsdoc/releases/tag/v4.8.1))
`@returns` | "`@override` tag allows missing ... `@returns` tags" (#1 above) | [`require-returns`](https://github.com/gajus/eslint-plugin-jsdoc#require-returns) (since [v4.8.1](https://github.com/gajus/eslint-plugin-jsdoc/releases/tag/v4.8.1))
`@returns` | "`@abstract` tag allows `@returns` tag without `return` statement" (#4 above) | Supported automatically in [`require-returns-check`](https://github.com/gajus/eslint-plugin-jsdoc#require-returns-check)
`@param` | "`@override` tag allows missing `@param` ... tags" (#5 above) | Supported by [`require-param`](https://github.com/gajus/eslint-plugin-jsdoc#eslint-plugin-jsdoc-rules-require-param) with [`settings.jsdoc.overrideReplacesDocs`](https://github.com/gajus/eslint-plugin-jsdoc#eslint-plugin-jsdoc-settings-override-augments-extends-implements-ignore-without-accompanying-param-description-example-returns-throws-yields)

Finally, this large rule had a number of options we have implemented now in our own code base:

|Option|Accepted types|Replacement within `eslint-plugin-jsdoc` or tracking issue|
|--|--|--|
|"prefer"|object (item to replace keyed to replacement)|[`check-tag-names`](https://github.com/gajus/eslint-plugin-jsdoc#eslint-plugin-jsdoc-rules-check-tag-names) with [`settings.jsdoc.tagNamePreference`](https://github.com/gajus/eslint-plugin-jsdoc#eslint-plugin-jsdoc-settings-alias-preference)
|"preferType"|object (item to replace keyed to replacement)|[`check-types`](https://github.com/gajus/eslint-plugin-jsdoc#eslint-plugin-jsdoc-rules-check-types) can, in conjunction with [`settings.jsdoc.preferredTypes`](https://github.com/gajus/eslint-plugin-jsdoc#settings-to-configure-check-types-and-no-undefined-types), be used to arbitrarily remap to preferred types (or also forbid types); ~[#107](https://github.com/gajus/eslint-plugin-jsdoc/issues/107)~
|"requireReturn"|boolean|[`require-returns`](https://github.com/gajus/eslint-plugin-jsdoc#require-returns)
|"requireReturnType"|boolean|[`require-returns-type`](https://github.com/gajus/eslint-plugin-jsdoc#require-returns-type)
|"matchDescription"|string (regular expression)|[`require-description-complete-sentence`](https://github.com/gajus/eslint-plugin-jsdoc#eslint-plugin-jsdoc-rules-require-description-complete-sentence) and [`tag-lines`](https://github.com/gajus/eslint-plugin-jsdoc#eslint-plugin-jsdoc-rules-tag-lines) can handle subsets of this, but `matchDescription`, in allowing a custom regular expression, is more flexible and powerful (unless paragraph parsing is needed). Implemented as [`jsdoc/match-description`](https://github.com/gajus/eslint-plugin-jsdoc#eslint-plugin-jsdoc-rules-match-description) rule (in ~[#107](https://github.com/gajus/eslint-plugin-jsdoc/issues/107))~
|"requireParamDescription"|boolean|[`require-param-description`](https://github.com/gajus/eslint-plugin-jsdoc#eslint-plugin-jsdoc-rules-require-param-description)
|"requireReturnDescription"|boolean|[`require-returns-description`](https://github.com/gajus/eslint-plugin-jsdoc#require-returns-description)
|"requireParamType"|boolean|[`require-param-type`](https://github.com/gajus/eslint-plugin-jsdoc#eslint-plugin-jsdoc-rules-require-param-type)

<!--
    "prefer" enforces consistent documentation tags specified by an object whose properties mean instead of key use value (for example, "return": "returns" means instead of @return use @returns)
    "preferType" enforces consistent type strings specified by an object whose properties mean instead of key use value (for example, "object": "Object" means instead of object use Object)
    "requireReturn" requires a return tag:
        true (default) even if the function or method does not have a return statement (this option value does not apply to constructors)
        false if and only if the function or method has a return statement or returns a value e.g. async function (this option value does apply to constructors)
    "requireReturnType": false allows missing type in return tags
    "matchDescription" specifies (as a string) a regular expression to match the description in each JSDoc comment (for example, ".+" requires a description; this option does not apply to descriptions in parameter or return tags)
    "requireParamDescription": false allows missing description in parameter tags
    "requireReturnDescription": false allows missing description in return tags
    "requireParamType": false allows missing type in parameter tags
-->