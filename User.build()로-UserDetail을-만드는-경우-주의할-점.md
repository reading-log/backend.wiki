```java
@Override
public UserDetails loadUserByUsername(String email) throws UsernameNotFoundException {
  return memberRepository.findByEmail(email)
          .map(this::createUserDetails)
          .orElseThrow(() -> new UsernameNotFoundException("해당하는 회원을 찾을 수 없습니다."));
}

private UserDetails createUserDetails(Member member) {
  return User.builder()
          .username(member.getEmail())
          .password(member.getPassword())
          .roles(member.getRole().name())
          .build();
}
```
- 기존에는 일반 로그인을 처리시 `loadByUsername()`로 회원 조회 후 `User.builder()`를 사용해서 UserDeatail 객체로 매핑해서 반환하도록 구현
- User.builder()의 `roles()` 메서드는 자동으로 권한 데이터 앞에 `ROLE_`을 붙여주는걸 몰라서 일반 로그인 처리할 때 엄청 해맸음.

```java
@Override
public UserDetails loadUserByUsername(String email) throws UsernameNotFoundException {
    Member member = memberRepository.findByEmailAndRole(email, MemberRole.MEMBER_NORMAL)
                .orElseThrow(() -> new UsernameNotFoundException("해당하는 회원을 찾을 수 없습니다."));

    List<GrantedAuthority> authorities = new ArrayList<>();
    authorities.add(new SimpleGrantedAuthority(member.getRole().name()));

    return new User(member.getEmail(), member.getPassword(), authorities);
}
```
- User.builder()를 사용하지 않고, 권한을 직접 만들어서 User 객체에 넘겨서 반환하도록 변경함.
- User.builder()를 사용해서 처리할 수 있는 방법도 계속 생각해볼 예정..