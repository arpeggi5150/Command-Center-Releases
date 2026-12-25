# Command Center — public builds

This repository holds **public Windows builds only**. There is no source code here.

- Open the newest release and download `CommandCenter-<version>-setup.exe`, then run it. Windows SmartScreen may warn the first time, because the installer is not signed yet: click **More info**, then **Run anyway**.
- Silent install (no window, no questions): run `CommandCenter-<version>-setup.exe /S`; add `/D=C:\path` as the last argument for another folder. Every installer here takes the same switches, and `Uninstall Command Center.exe /S` removes it silently.
- Web version for Unraid (only your Tailscale devices can open it, sign-in on first visit): `CommandCenter-<version>-web-unraid.tar.gz`, with its Dockerfile, compose file and Unraid template inside.
- No login and no GitHub token are needed, to download or to update. Command Center checks this repository's releases and updates itself (Settings → Updates).
- Your accounts (Notion, Todoist, Google, Plaid and the rest) are connected by you in Setup and stay on your PC, encrypted. Nothing about them is in this build.
- Full public releases are normal releases. Test builds for friends are marked **Pre-release**.

## Command Center Dock (the dock on its own)

- Download `CommandCenterDock-<version>-setup.exe` from the same release and run it. It installs **Command Center Dock** for your user only (no admin prompt), with its own Start-menu entry. It does not need Command Center.
- On its first start, one setup window explains the dock and asks the few choices: on or off, which edge (bottom, top, left, right), always shown or pop-up, every display or the main one, start with Windows, and what a tap of the Windows key does (Shift+Win always opens Windows Start). The same window is its Settings later: right-click the dock's icon in the tray (by the clock) → **Dock settings…**, or start Command Center Dock again.
- The tray menu: show or hide the dock, dock on/off, Dock settings…, Check for updates…, Quit.
- Updates: **Update** in its settings checks this repository, downloads only what changed when it can, and a separate updater swaps the files after the dock closes. No login and no token.
- With Command Center: Command Center's own dock steps aside while Command Center Dock runs (one dock, not two), and the two share the Windows key. Settings → Dock → **Dock settings…** in Command Center opens the dock's own settings.
- Uninstall: Windows Settings → Apps → Installed apps → Command Center Dock → Uninstall. It removes the dock and its startup entry, leaves Command Center alone, and asks whether to keep your dock settings.

## Disclaimer

THIS SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, TITLE AND NON-INFRINGEMENT. YOU USE IT ENTIRELY AT YOUR OWN RISK. IN NO EVENT SHALL THE AUTHORS, DEVELOPERS, CONTRIBUTORS OR COPYRIGHT HOLDERS BE RESPONSIBLE OR LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE, INCLUDING BUT NOT LIMITED TO ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY OR CONSEQUENTIAL DAMAGES, LOSS OF DATA, LOSS OF PROFITS, BUSINESS INTERRUPTION, DAMAGE TO HARDWARE OR SOFTWARE, OR ANY OTHER LOSS OR HARM, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

Command Center connects to services you choose (for example banks, calendars and task lists). It never pays a bill or moves money, but you are solely responsible for checking any information it shows before you act on it, and for complying with the terms of every service you connect.
