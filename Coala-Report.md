# Initial findings

https://travis-ci.org/kingpusheen007/ncmpcpp/builds/328287557

http://termbin.com/44uq

Status: Red

## File types

Which file extensions did you enable linting, and which bears were used?

| Ext.  | Bears used
| ----- | -----------
| .*    | InvalidLinkBear, coalaBear, FilenameBear
| .yml  | YAMLLintBear, LineLengthBear
| .cpp  | CPPCleanBear, CPPCheckBear, ClangComplexityBear, GNUIndentBear
| .c    |    GNUIndentBear, CSecurityBear ,ClangComplexityBear

Which file types are not supported?

The files in my repository are supported to my knowledge.

Which file types had errors? ...

## Errors

<paste the sections of the build log which shows the types of linting issues>


## Auto-fixes

http://clbin.com wasn't responding, I used http://termbin.com as an alternative for this task. Although the coala-ci-log still didn't give a link so I manually copied it. And in the final build sans-whitespace.diff also did not give a link. I'm posting the link from the previous build for it(Build no. #13).

| File Name  | Location
| ----- | -----------
| sans-whitespace.diff | http://termbin.com/ld4x8 https://github.com/kingpusheen007/ncmpcpp/blob/coala-ci-patches/sans-whitespace-diff.txt
| with-whitespace.diff | http://termbin.com/yzbo https://github.com/kingpusheen007/ncmpcpp/blob/coala-ci-patches/with-whitespace-diff.txt


# Manual lint removal results

https://travis-ci.org/kingpusheen007/ncmpcpp/builds/329935230

Status: Green

## File types

Which file types did you succeed to lint (clean)? .h and .cpp files

Which file types still have errors?

Which bears still report errors? 

## Analysis

I had to remove CPPCleanBear and CPPCheckBear because it didn't match the code I'm working on. It was not suitable. After that I only had a few errors and after editing a few files, the build was green.
## Error log
