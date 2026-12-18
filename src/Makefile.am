##
#	SWISH++
#	src/Makefile.am
#
#	Copyright (C) 1998-2026  Paul J. Lucas
#
#	This program is free software; you can redistribute it and/or modify
#	it under the terms of the GNU General Public License as published by
#	the Free Software Foundation; either version 2 of the Licence, or
#	(at your option) any later version.
#
#	This program is distributed in the hope that it will be useful,
#	but WITHOUT ANY WARRANTY; without even the implied warranty of
#	MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
#	GNU General Public License for more details.
#
#	You should have received a copy of the GNU General Public License
#	along with this program.  If not, see <http://www.gnu.org/licenses/>.
##

SUBDIRS =	pjl charsets encodings mod

bin_PROGRAMS =	index search extract

AM_CXXFLAGS =	$(SWISHXX_CXXFLAGS)
AM_CPPFLAGS =	-I$(top_srcdir)/lib -I$(top_builddir)/lib -I. -L$(top_srcdir)/lib

TIDY_FLAGS =	-Xtidy --compiler=$(CXX) -Xtidy --error=never -Xtidy --files=-
ITIDY_FLAGS =	$(TIDY_FLAGS) -Xtidy --verbose=F
STIDY_FLAGS =	$(TIDY_FLAGS) -Xtidy --verbose=F
TIDY_CXXFLAGS =	$(CXXFLAGS) $(AM_CXXFLAGS) $(CPPFLAGS) $(AM_CPPFLAGS) -xc++

########## index ##############################################################

index_SOURCES =		conf_var.cpp \
			conf_bool.cpp \
			conf_filter.cpp \
			conf_unsigned.cpp \
			conf_percent.cpp \
			conf_set.cpp \
			conf_string.cpp \
			ChangeDirectory.cpp \
			ExcludeFile.cpp \
			file_info.cpp \
			file_list.cpp \
			filter.cpp \
			IncludeFile.cpp \
			IncludeMeta.cpp \
			index.cpp \
			indexer.cpp \
			index_segment.cpp \
			init_modules.cpp \
			init_mod_vars.cpp \
			iso8859-1.cpp \
			stop_words.cpp \
			TempDirectory.cpp \
			util.cpp \
			word_info.cpp \
			WordThreshold.cpp \
			word_util.cpp

if WITH_DECODING
index_SOURCES+=		encoded_char.cpp
endif

init_modules.cpp: mod/*/mod_*.h init_modules-sh
	./init_modules-sh > $@ || { rm -f $@; exit 1; }

init_mod_vars.cpp: mod/*/vars init_mod_vars-sh
	./init_mod_vars-sh > $@ || { rm -f $@; exit 1; }

index_LDADD =

if WITH_HTML
index_LDADD+=		$(top_builddir)/src/mod/html/libhtml.a
endif
if WITH_ID3
index_LDADD+=		$(top_builddir)/src/mod/id3/libid3.a
endif
if WITH_LATEX
index_LDADD+=		$(top_builddir)/src/mod/latex/liblatex.a
endif
if WITH_MAIL
index_LDADD+=		$(top_builddir)/src/mod/mail/libmail.a
endif
if WITH_MAN
index_LDADD+=		$(top_builddir)/src/mod/man/libman.a
endif
if WITH_RTF
index_LDADD+=		$(top_builddir)/src/mod/rtf/librtf.a
endif

index_LDADD+=		$(top_builddir)/src/charsets/libcharsets.a \
			$(top_builddir)/src/encodings/libencodings.a \
			$(top_builddir)/src/pjl/libpjl.a \
			$(top_builddir)/lib/libgnu.a

########## search #############################################################

search_SOURCES =	conf_var.cpp \
			conf_bool.cpp \
			conf_enum.cpp \
			conf_unsigned.cpp \
			conf_string.cpp \
			classic_formatter.cpp \
			file_info.cpp \
			file_list.cpp \
			index_segment.cpp \
			init_mod_vars.cpp \
			iso8859-1.cpp \
			query.cpp \
			query_node.cpp \
			ResultsFormat.cpp \
			results_formatter.cpp \
			search.cpp \
			stem_word.cpp \
			token.cpp \
			util.cpp \
			word_info.cpp \
			word_util.cpp \
			xml_formatter.cpp

if WITH_SEARCH_DAEMON
search_SOURCES+=	Group.cpp \
			search_daemon.cpp \
			search_thread.cpp \
			SearchDaemon.cpp \
			SocketAddress.cpp \
			User.cpp
endif

search_LDADD =		$(top_builddir)/src/charsets/libcharsets.a \
			$(top_builddir)/src/encodings/libencodings.a \
			$(top_builddir)/src/pjl/libpjl.a \
			$(top_builddir)/lib/libgnu.a

########## extract ############################################################

extract_SOURCES =	conf_var.cpp \
			conf_bool.cpp \
			conf_filter.cpp \
			conf_unsigned.cpp \
			conf_set.cpp \
			conf_string.cpp \
			ExcludeFile.cpp \
			extract.cpp \
			ExtractFile.cpp \
			filter.cpp \
			index_segment.cpp \
			init_mod_vars.cpp \
			iso8859-1.cpp \
			postscript.cpp \
			stop_words.cpp \
			util.cpp \
			word_util.cpp

extract_LDADD =		$(top_builddir)/src/charsets/libcharsets.a \
			$(top_builddir)/src/encodings/libencodings.a \
			$(top_builddir)/src/pjl/libpjl.a \
			$(top_builddir)/lib/libgnu.a

itidy:
	@find . -name '*.cpp' | include-tidy $(ITIDY_FLAGS) $(TIDY_CXXFLAGS)

stidy:
	@find . -name '*.cpp' | symbol-tidy $(STIDY_FLAGS) $(TIDY_CXXFLAGS)

# vim:set noet sw=8 ts=8:
