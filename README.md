# Video Link Toolkit

Prepare a batch of video URLs without sending your list to a server. This standalone HTML tool runs offline in a modern browser.

## Prepare a download list

1. Download index.html and open it in your browser. Paste space-separated links or one URL per line. Keep punctuation outside the URLs.
2. Select **MissAV only** to isolate missav.com and missav.ws links, including subdomains. Leave it off for a mixed list.
3. Copy the results or export a TXT file. Review the list before passing it to another app.

## Example

Paste these synthetic addresses with the filter enabled.

    https://missav.com/example
    https://example.org/clip
    https://missav.com/example
    https://missav.ws/sample

Expected output is two links in the original order, with one duplicate and one unrelated address removed.

## Limits and privacy

The browser normalizes HTTP and HTTPS URLs. Query strings and fragments remain distinct. Links with embedded credentials are skipped. Avoid sharing exported URLs containing private tokens. No requests are made to pasted addresses. The tool does not check availability, extract streams or download videos.

## Downloading from supported sites

This project promotes [FliFlik UltConv](https://fliflik.com/?utm_source=github&utm_medium=referral&utm_campaign=video_link_toolkit&utm_content=readme). On Windows and macOS, you can queue multiple supported video links and choose MP4, MKV or MOV. Check site compatibility before starting a batch. The domain filter does not imply UltConv compatibility. Only download media you have permission to save.
