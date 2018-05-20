<document xmlns:msxsl="urn:schemas-microsoft-com:xslt" xmlns:ddue="http://ddue.schemas.microsoft.com/authoring/2003/5" xmlns:xlink="http://www.w3.org/1999/xlink">
<file name="8c77f2fc-98e9-eb08-9730-b9692676b479" />

# Jikan Class<span id="PageHeader"> </span>
 

**Namespace:** <a href="ad62b442-2265-c407-7fac-bbc2e4667d86">JikanDotNet</a><br />**Assembly:** JikanDotNet (in JikanDotNet.dll) Version: 1.0.1

## Constructor Syntax

**C#**<br />
``` C#
public Jikan(
	bool useHttps,
	bool surpressException = true
)
```

#### Parameters

 <dl><dt>useHttps</dt>
<dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System<span class="languageSpecificText"><span class="cs">.</span><span class="vb">.</span><span class="cpp">::</span><span class="nu">.</span><span class="fs">.</span></span>Boolean</a><br />Should client send SSL encrypted requests.</dd>
<dt>surpressException (Optional)</dt>
<dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System<span class="languageSpecificText"><span class="cs">.</span><span class="vb">.</span><span class="cpp">::</span><span class="nu">.</span><span class="fs">.</span></span>Boolean</a><br />Should exception be thrown in case of failed request. If true, failed request return null.</dd>
</dl> 

The <a href="96a3cb75-b1a5-590f-eae3-de9d5a40f67b">Jikan</a> type exposes the following members.

## Methods

 <table><tr><th>Name</th><th>Description</th></tr><tr></tr><tr><td><a href="GetAnime">GetAnime(Int64)</a></td><td>
Return anime with given MAL id.
</td></tr><tr><td><a href="GetAnime">GetAnime(Int64, AnimeExtension)</a></td><td>
Return anime with given MAL id.
</td></tr><tr><td><a href="">GetAnimeTop()</a></td><td>
Return list of top anime.
</td></tr><tr><td><a href="">GetAnimeTop(Int32)</a></td><td>
Return list of top anime.
</td></tr><tr><td><a href="">GetAnimeTop(TopAnimeExtension)</a></td><td>
Return list of top anime.
</td></tr><tr><td><a href="">GetAnimeTop(Int32, TopAnimeExtension)</a></td><td>
Return list of top anime.
</td></tr><tr><td><a href="Getcharacter">GetCharacter(Int64)</a></td><td>
Return character with given MAL id.
</td></tr><tr><td><a href="Getcharacter">GetCharacter(Int64, CharacterExtension)</a></td><td>
Return character with given MAL id.
</td></tr><tr></tr><tr><td><a href="GetManga">GetManga(Int64)</a></td><td>
Return manga with given MAL id.
</td></tr><tr><td><a href="GetManga">GetManga(Int64, MangaExtension)</a></td><td>
Return manga with given MAL id.
</td></tr><tr><td><a href="">GetMangaTop()</a></td><td>
Return list of top manga.
</td></tr><tr><td><a href="">GetMangaTop(Int32)</a></td><td>
Return list of top manga.
</td></tr><tr><td><a href="">GetMangaTop(TopMangaExtension)</a></td><td>
Return list of top manga.
</td></tr><tr><td><a href="">GetMangaTop(Int32, TopMangaExtension)</a></td><td>
Return list of top manga.
</td></tr><tr><td><a href="GetPerson">GetPerson(Int64)</a></td><td>
Return person with given MAL id.
</td></tr><tr><td><a href="GetPerson">GetPerson(Int64, PersonExtension)</a></td><td>
Return person with given MAL id.
</td></tr><tr><td><a href="">GetSchedule</a></td><td>
Return current season schedule.
</td></tr><tr><td><a href="">GetSeason()</a></td><td>
Return current season preview.
</td></tr><tr><td><a href="">GetSeason(Int32, Seasons)</a></td><td>
Return season preview.
</td></tr><tr></tr><tr><td><a href="b38f683e-16d4-2fde-e1cc-da5406f831a8">SearchAnime(String)</a></td><td>
Return list of results related to search.
</td></tr><tr><td><a href="">SearchAnime(String, AnimeSearchConfig)</a></td><td>
Return list of results related to search.
</td></tr><tr><td><a href="">SearchAnime(String, Int32)</a></td><td>
Return list of results related to search.
</td></tr><tr><td><a href="">SearchAnime(String, Int32, AnimeSearchConfig)</a></td><td>
Return list of results related to search.
</td></tr><tr><td><a href="">SearchCharacter(String)</a></td><td>
Return list of results related to search.
</td></tr><tr><td><a href="">SearchCharacter(String, Int32)</a></td><td>
Return list of results related to search.
</td></tr><tr><td><a href="">SearchManga(String)</a></td><td>
Return list of results related to search.
</td></tr><tr><td><a href="">SearchManga(String, MangaSearchConfig)</a></td><td>
Return list of results related to search.
</td></tr><tr><td><a href="">SearchManga(String, Int32)</a></td><td>
Return list of results related to search.
</td></tr><tr><td><a href="">SearchManga(String, Int32, MangaSearchConfig)</a></td><td>
Return list of results related to search.
</td></tr><tr><td><a href="">SearchPerson(String)</a></td><td>
Return list of results related to search.
</td></tr><tr><td><a href="">SearchPerson(String, Int32)</a></td><td>
Return list of results related to search.
</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td></tr></table> 
<a href="#PageHeader">Back to Top</a>