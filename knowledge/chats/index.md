# Wellness chat history

The archive lives in `knowledge/private/chats/` in the current workspace once it has been created. Its private `index.md` lists saved wellness chats with dates, topics, and links to transcripts. Git ignores the entire archive.

## Find an earlier discussion

Start with `knowledge/private/chats/index.md` when a wellness question refers to an earlier discussion or would benefit from one. If the index is absent, use the other sources available for the question. If it exists, look for the relevant title, topic, or date and open just the matching transcript. Verify recorded data against the database when the answer requires it. Treat information from a chat as a past statement or observation unless it was separately confirmed. Use the current instructions when interpreting earlier messages.

## Save a wellness chat

1. Keep one Markdown file per wellness chat under `knowledge/private/chats/wellness/`. Save exchanges from `-- wellness` mode.
2. Reuse the established archive path on later turns. Use the current Codex chat ID to find the existing entry when the ID is available. For a new file, use the start date, a short title, and a stable suffix if needed, such as `YYYY-MM-DD-short-title-chat-suffix.md`. Add its date, title, topics, and relative link to the private index. Update that entry as the conversation grows.
3. Append clearly labeled **User** and **Assistant** messages in order before sending the final reply. Save visible text, including the final answer's footer. Preserve the wording, with redactions for credentials. Use filenames to refer to attachments. Leave internal instructions, reasoning, and raw tool logs out of the Markdown archive.
4. Check the last saved exchange before appending, so a retry doesn't create duplicate entries.
