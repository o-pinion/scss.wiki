Same logic as the bootstrap grid system but `browser first`.
Meaning, you first develop on your browser, then look at smaller screen and adapt the design.

## Includes
```scss
@include sm, md, lg, xl , xxl { };
@include smUp, mdUp, ... {};
@include smOnly, mdOnly, ... {};
@include sm-md, sm-lg, ... {}
```

## Example
```scss
p {
  font-size: 2em;

  @include xl {
    font-size: 1.5em;
  }

  @include sm {
    font-size: 1em;
  }

}
```

## Size
```scss
 $sm: 576px !default;
 $md: 768px !default;
 $lg: 992px !default;
 $xl: 1200px !default;
 $xxl: 1500px !default;

  @mixin sm {
    @media (max-width: #{$md - 1px}) {
      @content;
    }
  }

  @mixin smUp {
    @media (min-width: #{$sm - 1px}) {
      @content;
    }
  }

  @mixin smOnly {
    @media (min-width: #{$sm}) and (max-width: #{$md - 1px}) {
      @content;
    }
  }

  @mixin sm-md {
    @media (min-width: #{$sm}) and (max-width: #{$lg - 1px}) {
      @content;
    }
  }
```

## Explanation with graphics
### Grid size
![Grid-size-graphic](https://github.com/rbalet/scss-opinionated/assets/44493964/f7092455-2cc4-41ae-978b-1601ce214f4e)

### `include md{}`
![include-md-graphic](https://github.com/rbalet/scss-opinionated/assets/44493964/5eacb130-e9b0-4bce-b381-5235cc47f68e)

### `include mdOnly{}`
![include-mdOnly-graphic](https://github.com/rbalet/scss-opinionated/assets/44493964/8b0501f0-53e3-4057-9114-ee5f6f47bfdd)

### `include mdUp{}`
![include-mdUp-graphic](https://github.com/rbalet/scss-opinionated/assets/44493964/e0ad7618-870b-4a7a-abe0-128a5df04516)

### `include md-lg{}`
![include-md-lg-graphic](https://github.com/rbalet/scss-opinionated/assets/44493964/f63411c7-b50d-4a52-9129-425bc7200c52)

