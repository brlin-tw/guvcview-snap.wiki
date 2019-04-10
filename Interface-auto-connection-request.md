## Maintenance
* [x] [The `store` topic category in the Snapcraft Forum](https://forum.snapcraft.io/t/interface-auto-connect-request-for-the-guvcview-snap-personal-files/10858)

## Interface auto-connect request for the guvcview snap
Dear @reviewers, I would like to request the following interface auto-connections for <https://snapcraft.io/guvcview> according to the [process for aliases, auto-connections and tracks](https://forum.snapcraft.io/t/process-for-aliases-auto-connections-and-tracks/455).

| Interface Name | Reasoning |
| :-: | :-: |
| `personal-files`<br>read/write access<br>`$HOME/.config/guvcview2` | This is the directory that the application stores its configuration (per video device, e.g. `$HOME/.config/guvcview2/video0`) ([source](https://sourceforge.net/p/guvcview/git-master/ci/master/tree/guvcview/guvcview.c#l122)) |

---

Thanks in advance!