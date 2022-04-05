# 1. 도입 이유

프로젝트 내의 작품을 업로드하거나 게시물을 업로드 할 때, 내용에 같이 딸려가야 하는 데이터가 있었다.<br/>
작품페이지의 경우 이미지가 개수 제한 없이 업로드 되며, 게시글의 경우 이미지와 태그 리스트가 같이 올라가게 된다.<br/>
이 때, 리스트로 올라가는 이미지나 태그의 개수만큼 저장을 하기 위해서, 기존에 스프링 데이터 jpa 에서 가지고 있는 save를 사용하였다.<br/>

save를 사용하게 되면 한 번에 한 데이터만 db에 저장할 수 있으므로 리스트의 길이만큼 인서트 쿼리가 발생하고,<br/>
이는 게시글 작성 시에 **이미지 개수 이상의 쿼리**가 기본적으로 나갈 수 밖에 없다는 걸 의미했다.<br/>
따라서 쿼리의 개수를 줄이고, 이를 효율적으로 진행하기 위해서 벌크로 데이터를 집어넣는 방법을 찾게 되었다. 

### 기존코드
```java
@Transactional
    public int createPost(Long accountId, PostRequestDto.PostCreate dto, List<MultipartFile> imgFile) {
        Account account = accountRepository.findById(accountId).orElseThrow(() -> new ApiRequestException(ErrorCode.NO_USER_ERROR));
        if (account.getPostCreateCount() >= 5) {
            throw new ApiRequestException(ErrorCode.DAILY_WRITE_UP_BURN_ERROR);
        }
        Post post = Post.of(account, dto);
        Post savedPost = postRepository.save(post);
        if(imgFile!=null){
            imgFile.forEach((file) -> {
                String img_url = fileProcessService.uploadImage(file);
                PostImage postImage = PostImage.builder().post(post).postImg(img_url).build();
                postImageRepository.save(postImage);
            });
        }
        setPostTag(dto.getHashTag(), savedPost);
        account.upPostCountCreate();
        return 5 - account.getPostCreateCount();
    }
```

# 2. 문제 상황
프로그램의 각 테이블의 pk 자동증가 전략을 테이블에 종속적이게 identity로 설정하였으나,<br/>
Hibernate 자체에서 Identity 식별자 생성 방식의 경우 JDBC 수준에서 batch insert를 비활성화 시켜서 사용할 수가 없었다.<br/>
그 이유는 하이버네이트에서 Transactional Write Behind라는 방식을 사용하고 있고, 이는 마지막까지 영속성 컨텍스트에서 데이터를 가지고 있어서<br/>
트랜잭션 커밋이 될 때까지 내부 쿼리 저장소에 모아뒀다가 한번에 실행되는 방식이다. <br/>
하지만 Identity 전략의 경우, insert가 실행되기 전까지는 Id에 대한 할당값을 알 수 없기 때문에, 배치 인서트 데이터 중 어떤 것이 먼저인지, 알 수 없어서 Batch Insert를 진행할 수 없다.

# 3. 해결 방안



### 서비스단에서 변경되어 간단해진 코드
```java
@Transactional
    public int createPost(Long accountId, PostRequestDto.PostCreate dto, List<MultipartFile> imgFile) {
        Account account = accountRepository.findById(accountId).orElseThrow(() -> new ErrorCustomException(ErrorCode.NO_USER_ERROR));
        if (account.getPostCreateCount() >= 1000) {
            throw new ErrorCustomException(ErrorCode.DAILY_POST_WRITE_UP_BURN_ERROR);
        }
        Post post = Post.of(account, dto);
        Post savedPost = postRepository.save(post);
        setPostImage(imgFile, post);
        setPostTag(dto.getHash_tag(), savedPost);
        account.upPostCountCreate();
        return 5 - account.getPostCreateCount();
    }
```

