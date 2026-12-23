# 개인정보처리방침 · Privacy Policy

Feather Play (게시자: DOOSOLUTION 두오솔루션) · 시행일 2026-12-23

## 한국어

Feather Play 는 Windows PC 에서 동작하는 음악 · 영상 플레이어입니다. 두오솔루션(DOOSOLUTION)은 Feather Play 를 위한 서버를 운영하지 않으며, 사용자의 개인정보를 수집 · 저장 · 전송 · 판매하지 않습니다.

**PC 안에만 저장하는 정보**
- 재생목록, 이어 듣기 위치, 설정: 사용자 PC 의 앱 설정 폴더
- 웹디스크(WebDAV) 비밀번호와 클라우드(Google 드라이브 · Dropbox · OneDrive) 로그인 토큰: Windows 자격 증명 관리자

이 정보는 두오솔루션이나 다른 누구에게도 보내지 않습니다. 연결을 지우면 저장된 비밀번호와 토큰도 함께 지워집니다.

**클라우드 연결 (사용자가 직접 연결한 경우에만)**
- 사용자가 브라우저에서 해당 서비스에 직접 로그인하고 권한을 허락합니다. 두오솔루션은 비밀번호를 보거나 받지 않습니다.
- 요청하는 권한은 파일 목록 보기와 파일 읽기(재생)뿐입니다. 파일을 만들거나 바꾸거나 지우지 않습니다.
  - Dropbox: `files.metadata.read`, `files.content.read`, `account_info.read`
  - Google 드라이브: `drive.readonly`
  - OneDrive: `Files.Read`, `User.Read`, `offline_access`
- 파일 목록과 내용은 사용자 PC 와 해당 서비스(Google · Dropbox · Microsoft) 사이에서만 오가며, 재생하는 동안 메모리에서만 쓰입니다. 계정 이메일은 연결 이름을 보여 주는 데만 씁니다.
- Google API 에서 받은 정보의 사용은 [Google API 서비스 사용자 데이터 정책](https://developers.google.com/terms/api-services-user-data-policy)(제한된 사용 요건 포함)을 따릅니다.

**업데이트 확인**
- 새 버전이 있는지 GitHub(github.com)의 공개 릴리스 정보를 읽습니다. 이때 GitHub 에는 일반적인 인터넷 접속 정보(IP 주소 등)가 전달되며, GitHub 의 개인정보처리방침이 적용됩니다.

**문의**: https://github.com/dooslab/feather-play-release/issues

이 방침이 바뀌면 이 문서를 고치고 시행일을 바꿉니다.

## English

Feather Play is a music and video player for Windows. DOOSOLUTION runs no server for Feather Play and does not collect, store, transmit or sell any personal data.

**Stored only on your PC**
- Playlist, resume positions and settings: the app's settings folder on your PC
- WebDAV passwords and cloud (Google Drive, Dropbox, OneDrive) sign-in tokens: Windows Credential Manager

None of this is sent to DOOSOLUTION or anyone else. Removing a connection also deletes its stored password or token.

**Cloud connections (only if you connect one)**
- You sign in to the service yourself in your browser and grant access. DOOSOLUTION never sees or receives your password.
- Only permission to list and read files (for playback) is requested. Feather Play never creates, changes or deletes files.
  - Dropbox: `files.metadata.read`, `files.content.read`, `account_info.read`
  - Google Drive: `drive.readonly`
  - OneDrive: `Files.Read`, `User.Read`, `offline_access`
- File lists and contents travel only between your PC and that service (Google, Dropbox, Microsoft) and are kept in memory only while playing. Your account email is used only to label the connection.
- Feather Play's use of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

**Update check**
- Feather Play reads public release information from GitHub (github.com) to see whether a new version exists. GitHub receives ordinary connection data (such as your IP address), and GitHub's privacy policy applies.

**Contact**: https://github.com/dooslab/feather-play-release/issues

If this policy changes, this document and its effective date will be updated.
