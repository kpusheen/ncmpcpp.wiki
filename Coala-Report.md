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

https://travis-ci.org/kingpusheen007/ncmpcpp/builds/329217567

https://github.com/kingpusheen007/ncmpcpp/commit/2e5c1f2dc5bb509705ead438ac0d001ae3b98996

Status: Red

## File types

Which file types did you succeed to lint (clean)?

Which file types still have errors? Cpp

Which bears still report errors? CPPCleanBear, CPPCheckBear

## Analysis

There 2 types of error I wasn't able to fix. 1 occurred from CPPCleanBear and 1 from CPPCheckBear. These 2 types of errors are occurring repeatedly and due to my current limited knowledge of CPP I'm not able to fix them.

## Error log

src/global.h
|  33| externÂ·BaseScreenÂ·*myScreen;
|    | [NORMAL] CPPCleanBear:
|    | static data 'myScreen'

src/global.h
|  36| externÂ·BaseScreenÂ·*myLockedScreen;
|    | [NORMAL] CPPCleanBear:
|    | static data 'myLockedScreen'

src/global.h
|  39| externÂ·BaseScreenÂ·*myInactiveScreen;
|    | [NORMAL] CPPCleanBear:
|    | static data 'myInactiveScreen'

src/global.h
|  42| externÂ·NC::WindowÂ·*wHeader;
|    | [NORMAL] CPPCleanBear:
|    | static data 'wHeader'

src/global.h
|  45| externÂ·NC::WindowÂ·*wFooter;
|    | [NORMAL] CPPCleanBear:
|    | static data 'wFooter'

src/global.h
|  48| externÂ·size_tÂ·MainStartY;
|    | [NORMAL] CPPCleanBear:
|    | static data 'MainStartY'

src/global.h
|  51| externÂ·size_tÂ·MainHeight;
|    | [NORMAL] CPPCleanBear:
|    | static data 'MainHeight'

src/global.h
|  54| externÂ·boolÂ·SeekingInProgress;
|    | [NORMAL] CPPCleanBear:
|    | static data 'SeekingInProgress'

src/global.h
|  58| externÂ·std::stringÂ·VolumeState;
|    | [NORMAL] CPPCleanBear:
|    | static data 'VolumeState'

src/global.h
|  61| externÂ·boost::posix_time::ptimeÂ·Timer;
|    | [NORMAL] CPPCleanBear:
|    | static data 'Timer'




src/title.cpp
|  54| Â»   Â»   Â»   Â·Â·Â·Â·Â·Â·Â·Â·Â·<<Â·NC::FormattedColor::End<>(Config.volume_color);
|    | [NORMAL] CPPCheckBear (uninitMemberVar):
|    | Member variable 'Configuration::seek_time' is not initialized in the constructor.

src/title.cpp
|  54| Â»   Â»   Â»   Â·Â·Â·Â·Â·Â·Â·Â·Â·<<Â·NC::FormattedColor::End<>(Config.volume_color);
|    | [NORMAL] CPPCheckBear (uninitMemberVar):
|    | Member variable 'Configuration::volume_change_step' is not initialized in the constructor.

src/title.cpp
|  54| Â»   Â»   Â»   Â·Â·Â·Â·Â·Â·Â·Â·Â·<<Â·NC::FormattedColor::End<>(Config.volume_color);
|    | [NORMAL] CPPCheckBear (uninitMemberVar):
|    | Member variable 'Configuration::message_delay_time' is not initialized in the constructor.

src/title.cpp
|  54| Â»   Â»   Â»   Â·Â·Â·Â·Â·Â·Â·Â·Â·<<Â·NC::FormattedColor::End<>(Config.volume_color);
|    | [NORMAL] CPPCheckBear (uninitMemberVar):
|    | Member variable 'Configuration::lyrics_db' is not initialized in the constructor.

src/title.cpp
|  54| Â»   Â»   Â»   Â·Â·Â·Â·Â·Â·Â·Â·Â·<<Â·NC::FormattedColor::End<>(Config.volume_color);
|    | [NORMAL] CPPCheckBear (uninitMemberVar):
|    | Member variable 'Configuration::lines_scrolled' is not initialized in the constructor.

src/title.cpp
|  54| Â»   Â»   Â»   Â·Â·Â·Â·Â·Â·Â·Â·Â·<<Â·NC::FormattedColor::End<>(Config.volume_color);
|    | [NORMAL] CPPCheckBear (uninitMemberVar):
|    | Member variable 'Configuration::search_engine_default_search_mode' is not initialized in the constructor.

src/title.cpp
|  54| Â»   Â»   Â»   Â·Â·Â·Â·Â·Â·Â·Â·Â·<<Â·NC::FormattedColor::End<>(Config.volume_color);
|    | [NORMAL] CPPCheckBear (uninitMemberVar):
|    | Member variable 'Configuration::locked_screen_width_part' is not initialized in the constructor.

