# Wording / microcopy reference

Principles adapted from Cuvii's skills (cuvii.dev/skills);
paraphrased, no files bundled. Applies to UI copy — buttons,
labels, errors, status text — in any language. Long-form
Chinese prose additionally follows `chinese-prose.md`.

- **Buttons are verb + object:** 「保存更改」「导出报表」,
  never a bare 「确定」/「OK」 when the action has a name.
  The button says what happens, not that something happens.
- **Errors say what's wrong and how to fix it, with specifics:**
  「邮箱格式不对，缺少 @」 beats 「输入有误」. Name the field,
  the problem, and the remedy in one breath.
- **The verb matches the actual operation:** removing someone
  from a project is 「移出项目」, not 「删除成员」 — the
  account still exists. Destructive-sounding words for
  reversible actions scare users out of correct clicks, and
  soft words for destructive actions do the opposite damage.
- **Toggle labels are affirmative:** 「显示已完成」 with an
  on/off state, never 「隐藏已完成」 toggled on meaning shown.
  The label names the thing; the switch carries the state.
- **Report success and failure counts:** batch results say
  「成功 8，失败 2」 with the failures reachable, never a
  blanket 「操作完成」 over partial failure.
- **Labels are always visible;** placeholder text is an example
  of format only (「如 138 0000 0000」), never the label —
  it vanishes exactly when the user needs it.
- **Undo over confirm when reversible:** do it, offer undo.
  Confirmation dialogs are reserved for irreversible or
  destructive actions; confirm-everything trains click-through.
- **Status text reuses the button's verb:** 「保存更改」 →
  「正在保存…」 → 「已保存」. Same verb through the lifecycle
  so the user can trace cause to effect.
- **Links name their destination:** 「查看部署日志」,
  never 「点这里」/「更多」 standing alone.
- **Cut filler:** every word in a label, hint, or empty state
  earns its place; if deleting it changes nothing, delete it.
